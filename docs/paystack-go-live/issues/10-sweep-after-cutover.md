# 10: what the reconciliation sweep does to test-mode rows after cutover

**Type:** task (AFK: read `server/reconcilePayments.ts`, its tests, and production's `payment_transactions`)
**Status:** resolved (2026-12-18)
**Blocked by:** none

## Question

Once Render holds the live key, any test-mode `payment_transactions` row still at `initialized` gets checked with `GET /transaction/verify/{reference}` against the live integration. That returns `transaction_not_found`: ticket 30's "third state". What does the sweep (tickets 33–35) do with such a row? Can it mislabel one, or alert falsely, or touch a Subscription?

Done when: the behaviour is stated with file and line references, production is checked for rows at `initialized`, and either it's safe as is, or the fix needed before [08](08-run-the-cutover.md) is written as a new ticket.

## Answer

**Safe for the cutover.** After cutover, a test-mode row that Paystack doesn't recognise gets a flag and nothing else. Its status isn't rewritten and no Subscription is touched. The flag is a false alert, but only three rows carry it, and they're known. Nothing has to change before [08](08-run-the-cutover.md).

The Question is narrower than the code. The sweep picks up `initialized`, `abandoned` **and** `failed` rows, not `initialized` alone.

### What the sweep does with an unknown reference

1. `server/reconcilePayments.ts:104` selects every row in `UNSETTLED_PAYMENT_STATES` (`server/paystack.ts:238`: `initialized`, `abandoned`, `failed`), oldest first, 100 per run. A written-off row stays in that set for good, so the sweep asks about it again on every run, forever.
2. `server/paystack.ts:176`: a 404, or any answer under 500 with `status: false`, comes back as `known: false`. A 5xx throws instead, so a Paystack outage is never read as an unknown reference.
3. `server/paystack.ts:204` turns `known: false` into `kind: "unrecognised"` before any write.
4. `server/reconcilePayments.ts:120` counts it as `unrecognised` and calls `flagForHuman`, then `continue`s. Nothing else is written.
5. `flagForHuman` (`server/reconcilePayments.ts:70`) PATCHes only `reconciliation_error` and `updated_at`, and only where `status=neq.success`.

- **Mislabel?** No. The status is never written on this path.
- **Touch a Subscription?** No. Only `recordVerifiedPayment`, reached through `kind: "settled"`, writes Subscriptions.
- **Alert falsely?** Yes, permanently. The flag is rewritten on every run, because the row never leaves the unsettled set.
- **Already proven in production, not just in the unit test** (`server/reconcile-payments.test.ts:168`). Two rows carry Paystack's real message, "Transaction reference not found.", written under today's test key (below).

### Production, read 2026-12-18 (read-only, service role, `jttycbhcziffiukpcwvd`)

**No rows at `initialized`.** There are four rows in total:

| id | status | created | flag today | after cutover |
|---|---|---|---|---|
| `be406a8c` | abandoned | 2026-09-25 | Transaction reference not found. | unchanged (ticket 30's orphan, on Chase Bank) |
| `f7e6b4bb` | abandoned | 2026-09-27 | Transaction reference not found. | unchanged |
| `3ed877d7` | success | 2026-09-27 | none | never swept again (user `5499b299`, the stage-10 test Subscription) |
| `f0d3ff9f` | abandoned | 2026-10-01 | none | **gains the flag.** A test-mode reference, unknown to the live integration |

The latest scheduled run (GitHub Actions `50182006450`, 2026-12-17 23:20Z) reported `{"examined":3,"died":1,"unrecognised":2}`. Those are the three abandoned rows. After cutover, expect `unrecognised: 3, died: 0` on every run. [05](05-test-checkout-after-ticket-34.md) adds one more test row. If it ends at `success`, it's never swept. If it ends `abandoned` before cutover, it becomes a fourth flagged row.

**Rule for reading the flag after cutover:** these test-mode rows (exclude them by `user_id`, the same rule decision 4 in [01](01-charting-decisions.md) uses for Subscriptions) carry "Transaction reference not found." by design. Any **other** row carrying that message is ticket 30's failure again: a live payment taken on a business that Render's key doesn't belong to.

### Found along the way: not a cutover risk, but a launch risk

- **Written-off rows can starve the batch.** Abandoned rows never leave the selection at `server/reconcilePayments.ts:104`, and it takes the **oldest** 100. Once production holds 100 abandoned checkouts (real Learners abandon checkouts often), every run examines only those, and a new `initialized` payment whose webhook failed is never reached. Today there are 3. The webhook is still the main path, so this disables only the backup, and silently.
- **`died` is overcounted.** `markPaymentDead` (`server/paystack.ts:251` → `writeIfUnsettled` at `:271`) matches an already-`abandoned` row, because `abandoned` is in the unsettled set. So `f0d3ff9f` is "killed" again on every run and counted in `died: 1` each time.
- **The schedule is not every ten minutes.** `.github/workflows/reconcile-payments.yml` asks for `*/10`, but GitHub ran it about every 4–6 hours on 2026-12-17. The workflow's own comment allows for drift. It matters for the "Render sleeping" fog: the sweep isn't a quick backup for a late webhook.

The first two go to a new ticket, [11](11-sweep-reexamines-written-off-rows.md), which does not block 08.
