# 11: the sweep re-examines written-off payments forever

**Type:** task (AFK: `/tdd`)
**Status:** open
**Blocked by:** none (does **not** block [08](08-run-the-cutover.md) or [09](09-live-proof.md))

## Question

How should the reconciliation sweep stop re-examining `abandoned` / `failed` payments every run, without losing ticket 33's path, where a Learner returns to the same Paystack link and settles a written-off reference?

Found in [10](10-sweep-after-cutover.md):

1. **Starvation.** `server/reconcilePayments.ts:104` takes the oldest 100 rows across `initialized`, `abandoned` and `failed`. Written-off rows never leave that set, so 100 of them fill every batch, and a newer `initialized` payment whose webhook failed is never swept. Production holds 3 today.
2. **`died` overcounted.** `markPaymentDead` → `writeIfUnsettled` (`server/paystack.ts:271`) matches a row that is already `abandoned`, so the same row is written off, and counted, on every run.

Candidate shapes to decide between (HITL, `/grilling`): order `initialized` first; bound written-off rows by age (the abandoned-link window Paystack actually honours); or a separate, slower pass for written-off rows.

Done when: a test with more than 100 written-off rows plus one `initialized` paid row fails before the fix and passes after; `died` counts only real transitions; the full suite and `tsc` are green.
