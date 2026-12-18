# 04: identify the Paystack business

**Type:** task (HITL: the operator, in the Paystack dashboard)
**Status:** resolved (2026-11-12)
**Blocked by:** none

## Question

Which of the two similarly named Paystack businesses is SpellCode's, by name?

The test, from domain-model-alignment ticket 30 ("How to tell the businesses apart"): **the correct business is the one whose transaction list contains `spellcode-963cdeab-a97c-40e4-8b2f-16a20889c376`.** Dashboard links can't target a business, so use the switcher at the top left.

Done when ticket 30 names both businesses (its "What to do", item 1), and records which one holds the live webhook URL. The live secret key used in [08](08-run-the-cutover.md) must come from this business.

## Answer

**SpellCode** is SpellCode's business. The operator read this from the dashboard on 2026-11-12.

| Business (switcher name) | `963cdeab` in Test Mode? | Live Webhook URL |
|---|---|---|
| **SpellCode** | **yes**, 2026-09-27 | `https://spellcode-backend.onrender.com/api/paystack/webhook` |
| **Chase Bank** | not checked; ticket 30 puts the orphaned ₦120,000 here | `https://mcmvshpzwxloxxncjuvq.supabase.co/functions/v1/paystack-webhook` |

- **The live webhook is already on the right business.** It points at Render's handler, which confirms the cutover wizard's "live-mode Webhook URL set, done 2026-09-28" after the fact.
- **Chase Bank is unrelated.** Its webhook goes to Supabase project `mcmvshpzwxloxxncjuvq`, and SpellCode's project is `jttycbhcziffiukpcwvd`. Nothing of Chase Bank's reaches SpellCode, and nothing on this map changes it.
- **SpellCode's live secret key ends `29dd`.** In [08](08-run-the-cutover.md), the key put on Render must end `29dd`. A key with any other ending came from the wrong business.
- Ticket 30's "What to do", item 1, now names both businesses.

The names aren't alike, despite ticket 30 calling them "similarly named". Either one was renamed, or the problem was the switcher's default rather than the names. Either way, the `963cdeab` test still decides which business is which, not the name.
