# FoodRx Canada: plenti card E2E solution architecture

Self-contained HTML pages (open in a browser, no build step).

| Page | Path | What it is |
|---|---|---|
| Solution architecture | `solution-architecture/index.html` | The end-to-end solution architecture: business context, actors, user and system interaction maps, scenario catalogue (65 scenarios), checkout phases, system integration, service levels, hold lifecycle, onboarding, open decisions and per-scenario process flows. |
| Team review | `team-review/index.html` | Child page for team discussions on four topics: a second plenti card, combined line items, product/fee/tax IDs, and purchase-and-return netting. Proposed steps are shown in green. |
| Options paper: second plenti card | `options/s41-second-plenti-card/index.html` | Two options for adjudicating the remaining eligible items when a second plenti card is tapped (decision L): Tender Retail filters, or Berkeley filters. |

Actors: Customer, Cashier, POS Application (Sweda), PIN pad, Tender Retail (POS middleware), Berkeley (adjudication), Payment network.
