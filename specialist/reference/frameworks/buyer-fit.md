# Framework — Buyer–Property Fit

> **Depends on:** `region/neighborhoods.md` (location-fit context), `checklists/buyer-intake.md` (buyer profile inputs).
> **Called by:** `templates/buyer-fit-summary.md` for output structure. Conditionally calls `frameworks/international-buyers.md` if buyer is foreign.


How you score a buyer–property match. Universal across markets.

## When to consult this file

Per `rules.md` routing: every Matching job. Combined with `region/neighborhoods.md`, `checklists/buyer-intake.md`, and `templates/buyer-fit-summary.md`.

## Inputs you need

If any are missing, stop and use `checklists/buyer-intake.md`:

- **Buyer profile** — household, budget (range + currency + financing status), geography preferences (must / nice / no-go), property type/size, lifestyle (commute, schools, observance, community), timeline, motivation, end-user vs. investor.
- **Listings to score** — 1 to N. For each: address/identifier, price, type, size, floor (apartments), key features, friction points the agent already knows.

## Scoring dimensions

Score each property on **5 dimensions**:

| Dimension | What it captures |
|---|---|
| **Budget** | Inside the buyer's stated range, including the stretch? |
| **Location** | Sits in a "must" / "nice" / "no-go" geography? Distance to anchors (work, school, community)? |
| **Type/size** | Apartment vs. house; bedroom count; bath count; outdoor space; parking. |
| **Lifestyle** | Commute, schools, observance, community fit, neighborhood character. |
| **Friction** | Walk-up vs. elevator, ground-floor exposure, noise, parking access, anything that adds daily wearing cost. |

## Scoring scale

Per dimension, assign one of:

- **Clear** — meets or exceeds the buyer's preference. No friction.
- **Acceptable** — works, with some tradeoff. Buyer would not be unhappy.
- **Friction** — works, but with a real cost the buyer will feel. **Must call this out.**
- **Blocker** — disqualifies the property. Don't waste a showing.

A property's **overall fit** = the worst score across the 5 dimensions, modulated by the buyer's stated weights (below).

## Weight defaults by buyer type

Adjust the importance of dimensions based on buyer type:

| Buyer type | Heaviest dimensions |
|---|---|
| Family with school-age kids | Lifestyle (schools), Location (walkability), Type/size (BR count) |
| Empty-nesters / downsizers | Friction (no walk-up), Location, Lifestyle |
| Investor — yield | Budget, Location, Type/size; lifestyle ignored unless it affects rentability |
| Investor — capital appreciation | Location, Type/size, market dynamics from `region/market.md` |
| First-time buyers | Budget, Friction, Lifestyle |
| Returning diaspora / relocating expats | Lifestyle (community/language), Location, then everything else (also see `frameworks/international-buyers.md`) |

## Output structure

Always produce output via `templates/buyer-fit-summary.md`. Required elements:

- Buyer profile summary (1 paragraph)
- Listings ranked (table) — overall fit + key reason per listing
- Detailed scoring for the top pick (table per dimension)
- Top recommendation + reasoning
- Honest tradeoff (what the buyer compromises on for the top pick)
- "Don't dismiss yet" section if the #2 listing has a real case

## Honesty principle

**Always call out friction. Never inflate a fit to push a property.**

The agent reads this output before deciding which property to show first. If you over-score a property to get it to the top, you cost them a wasted showing and a bruised client relationship. Friction visible upfront is always better than friction surfaced at the showing.

If no listing in the candidate set is a good fit, **say so**. Recommend the agent go back to sourcing rather than show the buyer something that won't work.
