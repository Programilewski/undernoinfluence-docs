---
description: "The business model: market reports sold to producers (decided 07.12), venues free, no ads, no pay-to-rank."
version: 1.0
owner: Paweł Milewski
updated: 2026-12-07
status: approved
---

# Business Model

**Changed 07.12.2026: producers pay, venues stay free** ([[decisions/product/producers-pay-for-reports-venues-stay-free]]). Warsaw venue owners, by the best account available, will not pay even 20–30 zł a month. The paying side is producers, large groups and small makers alike, buying market reports built from what venues pour and what people look for: where alcohol-free options are missing, menu share, prices, demand. A report buys information, never ranking, inclusion or placement. No ads, no pay-to-rank, no promoted placement — these would destroy the data authority the product is built on.

The venue analytics below stay as designed, now free: they keep owners maintaining their listing, which is what makes the producer reports current.

## Marketplace sides

- **B2C users** — people looking for a genuine alcohol-free offer nearby. Free, no login required.
- **Venue owners** — claim their venue, maintain their NoLo listing; free, including the insights below.
- **Producers (B2B, the paying side)** — buy market reports: gaps, menu share, prices, demand, never placement.
- **Administrators** — approve claims, moderate flags, control catalog data.

## Three analytics tiers

### Tier 1: Internal Only (You)

Never exposed to anyone. Exists for product decisions and growth strategy.

- App open patterns (when, where, device)
- Map viewport search heatmap (demand by area)
- Session flow funnels (drop-off analysis)
- User retention (DAU/WAU/MAU)
- Venue activation rate
- Geographic coverage gaps
- Flag abuse pattern detection
- Category growth trends

### Tier 2: Free Owner Dashboard

Basic insights every owner sees. Keeps them engaged and maintaining their listing.

- Profile views (weekly/monthly counter)
- Freshness status (decay bars, which products need reconfirmation)
- Checkmark status (earned or not, with general guidance)
- Flags received (which products, reconfirmation deadlines)
- Products listed (total count per category)

### Tier 3: Owner Insights (no paying side until decided; the same data, aggregated, feeds the producer reports)

Aggregated, anonymized data that helps owners make business decisions.

- Search demand in their area ("300 NoLo searches/week in your neighborhood")
- Visibility vs taps ("You appeared in 200 searches, 15 tapped your venue")
- Category interest ("Users view your beer section 3x more than mocktails")
- Peak search times ("Tuesday and Friday evenings are busiest")
- Filter trends ("Beer is most filtered in your district, but you don't carry it")
- Profile engagement (time spent vs area average, scroll depth)
- Competitive context ("You're one of 4 verified venues in your area" — no competitor names)
- Flag comparison (their rate vs platform average)
- Trend over time (all metrics with weekly/monthly trendlines)

Entitlement is per-feature, not per-plan-name — see [[tech/analytics#Analytics entitlement modules]].

## Pricing

Deferred until a sample report has been shown to producers after launch traction: what they would pay for decides the product and its price ([[decisions/product/producers-pay-for-reports-venues-stay-free]]). Venues pay nothing.

Detail and open questions live in [`pricing.md`](pricing.md).

## B2B acquisition

Primary channel: [[business/Growth Strategy#Physical Touchpoints]] plus the
[[product/features/Static Pages#Dla Lokali]] landing page.

## What UNI will not monetize

- Selling user data to third parties. A producer report holds facts about businesses (what venues pour, at what price) and anonymous counts, never anything about a person
- Pay-to-rank or promoted placement
- Ads in the product
- Sponsored search results
- Premium badges that can be bought instead of earned

## Connection to incentive design

The entire scoring and display system is designed so that venue owners improve their NoLo
offering to gain visibility. See [[product/features/Verified Checkmark]] — owners cannot pay
for a checkmark, they earn it through data quality. This creates a virtuous cycle: better
listings → better user experience → more users → more valuable market data → reports
producers will pay for.

## Key risks

| Risk | Status |
|---|---|
| Demand liquidity — too few users to make owner analytics valuable | Open, gated on launch traffic |
| Supply quality — listings decay faster than owners reconfirm | Mitigated by freshness decay + flagging |
| Monetization timing — charging before the data is worth paying for | Deferred until PMF, see pricing |
| Platform trust — flag abuse or gamed checkmarks | Mitigated by [[decisions/product/silent-flag-weighting]] |
| Compliance overhead | Tracked in [`../compliance/`](../compliance/README.md) |

## Related

- [`pricing.md`](pricing.md) · [`metrics.md`](metrics.md) · [`competitors.md`](competitors.md)
- [[business/Growth Strategy]] — acquisition channels
- [[decisions/product/no-pay-to-rank]] — why placement is never for sale
