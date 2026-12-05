# Positioning & Messaging Narrative Builder

Builds a specific, defensible **positioning statement and messaging house** — anchored against the real alternatives your buyer would otherwise choose — then stress-tests it against five pass/fail checks before anyone writes outreach, ads or a landing page from it.

**Companion repos:** [value-proposition-gem](https://github.com/zSofisticated/value-proposition-gem) · [icp-ideal-customer-profile-gem](https://github.com/zSofisticated/icp-ideal-customer-profile-gem) · [cold-outreach-personalizer](https://github.com/zSofisticated/cold-outreach-personalizer) · [linkedin-content-scorer](https://github.com/zSofisticated/linkedin-content-scorer)

---

## Why it exists

The ICP Gem decides *who* to pursue and the Outreach Personalizer decides *how to open the conversation* — but nothing decides *what the message actually is*. Most positioning statements fail for one of two reasons: they were never checked against a real alternative, or they're so generic that a competitor's name could be swapped in without anyone noticing. Better delivery can't fix a weak message; it just spreads generic messaging faster.

This tool uses the alternative-first approach popularised by April Dunford's positioning method, and won't call the work done until it passes five tests.

## What you get

- Competitive alternatives — what the buyer would do instead, including "do nothing"
- Differentiated value — what only you can claim, ranked by what buyers care about
- Market category and a one-sentence positioning statement
- A messaging house: core message, value pillars and a proof point for each
- A cross-check against your ICP, flagging any mismatch

## The five tests (pass/fail)

1. **Alternative-aware** — does it name what the buyer would do instead?
2. **Falsifiable** — could a competitor claim the same thing? If yes, it fails.
3. **Buyer-language** — would buyers use these words, or is it internal jargon?
4. **Proof-backed** — does every claim have proof?
5. **One sentence, one idea** — could someone repeat it after hearing it once?

Anything that fails goes back to the step responsible and is re-scored.

## Files

| File | What it is |
|---|---|
| [`positioning-narrative-builder-gem.md`](./positioning-narrative-builder-gem.md) | The system prompt — paste into a Gemini Gem, a Claude Project or a custom GPT |
| [`positioning-sample-input.md`](./positioning-sample-input.md) | Example: an embedded-analytics SaaS company and its alternatives |
| [`positioning-sample-output.md`](./positioning-sample-output.md) | The full messaging house and five-test scorecard for that example |

## Quick start

1. Open [`positioning-narrative-builder-gem.md`](./positioning-narrative-builder-gem.md).
2. Copy everything inside the code block under **System Prompt**.
3. Paste it as the instructions of a new Gemini Gem, Claude Project or custom GPT.
4. Describe your product, your segment, and what customers would do instead of buying from you.

## Use them together

1. **Positioning & Messaging Gem (this repo)** — defines *what* you say
2. **[ICP Gem](https://github.com/zSofisticated/icp-ideal-customer-profile-gem)** — defines *who* is worth pursuing
3. **[Value Proposition Builder](https://github.com/zSofisticated/value-proposition-gem)** — turns the positioning into quantified value for each buyer and partner
4. **[Cold Outreach Personalizer](https://github.com/zSofisticated/cold-outreach-personalizer)** — turns GO leads into personalised first lines
5. **[LinkedIn Content Scorer](https://github.com/zSofisticated/linkedin-content-scorer)** — checks posts against your positioning before they go out

---

## About

Built by **Zsofia Raffa** — GTM and AI growth expert with 15+ years of B2B marketing experience across EMEA.
[zsofisticated.com](https://zsofisticated.com) · [LinkedIn](https://www.linkedin.com/in/zsofia-raffa)

*License: MIT — free to fork, adapt, and use.*
