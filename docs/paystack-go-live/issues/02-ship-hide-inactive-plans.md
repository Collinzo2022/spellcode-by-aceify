# 02: ship "hide inactive plans"

**Type:** task (AFK, with the operator's go-ahead to push)
**Status:** resolved (2026-11-12)
**Blocked by:** none

## Question

Is `billing.accessOptions` returning only active plans in production?

The change is written and green on branch `fix/hide-inactive-plans`, but not yet committed: `server/routers/billing.ts` (filter `&is_active=eq.true`) plus `server/access-options.test.ts` (2 tests; the first failed before the fix). Full suite was 289 passed and 2 skipped, and `tsc` was clean (2026-11-12).

Done when: committed alone (no map files in the commit), fast-forwarded to `main` with the operator's go-ahead, `/api/version` shows the commit, and `GET /api/trpc/billing.accessOptions` returns only `full-access-one-time`. Glance at the Access page with a single card.

## Answer

Yes. Production's `billing.accessOptions` returns only `full-access-one-time` (₦120,000, `amount_minor 12000000`, `is_active: true`).

- The fix was already committed by itself as `8c15786` (`server/routers/billing.ts` and `server/access-options.test.ts`, no map files). The map came in the separate commit `b18fb52`. The Question's "not yet committed" was out of date by the time this ticket was worked.
- Re-checked before the push: 289 passed, 2 skipped, and `tsc --noEmit` was clean.
- The operator gave the go-ahead to push both commits, and `origin/main` fast-forwarded `7b421e8..b18fb52`.
- `/api/version` read back `commit b18fb52`, `startedAt 2026-11-12T19:03:24.217Z`.
- Before the deploy, `accessOptions` returned all three plans, including `full-access-3-month` and `full-access-6-month` at `is_active: false`. After it, the response holds only the one-time plan.
- Still open: the operator's visual check that the Access page shows a single card. The API read-back is the proof. The visual check only confirms the page.

Unblocks [05](05-test-checkout-after-ticket-34.md).
