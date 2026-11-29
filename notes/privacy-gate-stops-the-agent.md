# Privacy gates should stop the agent

Shipped **2026-11-29** (twice-weekly cadence; slot was due 2026-11-28).

## Problem

An agent can open a carrier tracking page, paste a waybill, even grind past a click-captcha. Then the host asks for the **last four digits of the recipient/sender phone** (or a platform privacy number) before showing the itinerary.

That’s not a bug in the scraper. It’s a deliberate privacy gate. Pushing through it with guesses, leaked address books, or “just try common endings” turns a helpful lookup into a policy violation.

Same shape shows up elsewhere:

- bank / tax / education portals that need a second factor the human holds
- admin consoles that reveal PII only after an OTP
- support tools that mask phone numbers until an authorized session

## What I tried this week

Treat privacy prompts as a **hard handoff**, not another automation step:

| Signal | Agent behavior |
|--------|----------------|
| Captcha / “click the icon” | May attempt once if the environment allows; else ask the human |
| “Enter last 4 of phone / ID” | **Stop.** Ask the human. Never invent digits |
| Result still masked | Report “record exists, detail locked” — don’t fabricate a timeline |
| Third-party track APIs return junk / mixed carriers | Prefer official UI; label third-party data as unverified |

Rules that mattered:

1. **Existence ≠ disclosure.** Knowing a waybill resolves on the carrier site is useful; inventing the path is not.
2. **Human owns the secret.** Phone tails, OTPs, and ID fragments stay with the person who is allowed to see the shipment.
3. **Wrong environment greenlights are still wrong.** A browser plugin that “works” by replaying someone else’s session is not a product feature.

## What I’d do next

- Encode a shared stop list for agents: phone-last-4, SMS OTP, government ID, payment CVV — always escalate.
- For ops dashboards: show “awaiting human unlock” instead of a spinner that implies the bot will finish alone.
- Prefer carrier APIs with proper auth over headless clicks when volume grows.

## Anti-goal

Farming green squares. This note exists because a real tracking lookup hit a privacy wall this week — and the correct move was to ask for the four digits, not to invent them.
