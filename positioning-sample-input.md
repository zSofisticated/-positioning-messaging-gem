# Sample Input: Northlane Analytics

**Product:** Northlane Analytics — an embeddable analytics dashboard that B2B SaaS companies drop into their own product, so their customers get usage charts and reports without the SaaS company building a data team.

**Segment for this session:** Series A-B B2B SaaS companies, 20-150 employees — matches the ICP already scored via `icp-ideal-customer-profile-gem` (company profile: B2B SaaS, Series A-C, 30-150 employees; buyer persona: VP Product or Head of Engineering; trigger: customers have started asking "can I see my usage data" in support tickets or sales calls).

**What we'd do instead (alternatives), as founders described them on sales calls:**
1. Build it in-house using an open-source charting library (e.g. Chart.js or D3) glued to the product's own database.
2. Embed a general-purpose BI tool (e.g. a Looker or Metabase instance) via iframe.
3. A named competitor, "ChartForge" — another embedded-analytics-as-a-service player.
4. Do nothing — keep pointing customers to a raw CSV export.

**What we think is different about us (unconfirmed, needs stress-testing):**
- "We're easier to set up than the alternatives."
- "Our dashboards look more modern."
- Confirmed/concrete: our SDK ships pre-built chart components that match the host product's own design system (via a theme config file), so the embedded dashboard doesn't look like a bolted-on iframe — competitor ChartForge's embed always renders inside a visibly separate iframe with its own fonts.
- Confirmed/concrete: setup takes one engineer roughly 2 days (per our last 4 onboarded customers' logged time), versus a reported 3-4 weeks for a self-built Looker/Metabase embed based on two customer references who tried that route first.

**Real customer quote (from a closed-won deal, name withheld):** "We tried wiring up Metabase ourselves for about a month before we found you — it technically worked but it never looked like part of our product, and our own customers kept asking support if it was a separate tool."
