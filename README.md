# Advent Calendar Pricing & Value Analysis

**Brands:** Renee (India), Revolution (UK), Clarins (UK), Dior (UK) | **Tools:** Excel, Power Query, DAX, Power BI | **Data as of:** 20 Dec 2026

## Business question

A mid-size beauty brand wants to launch an advent calendar next year. Based on how brands across the price ladder price, fill and discount theirs, what **price point, product mix and discount strategy** should it use?

## Summary of findings

These are indicative (see [Data quality](#data-quality-and-disclosure)). INR figures use approximate exchange rates.

| Calendar | Price per item (INR) | Claimed worth / price paid | Discount seen |
|---|---|---|---|
| Revolution UK, 24 items | 200 | 2.67x | 25% |
| Renee India, 12 items | 420 | 1.22x (vs MRP) | 18% (vs MRP) |
| Clarins UK, 24 items | 704 | 2.06x | 20% |
| Clarins UK, 12 items | 836 | 2.21x | 20% |
| Dior UK, 24 items | 3,221 | 1.03x | 0% |

- **Value claims shrink as the tier rises.** Mass and premium calendars advertise roughly 2x or more worth per rupee paid. Dior's is about 1x and relies on exclusivity.
- **Discounting follows positioning.** Revolution, Clarins and Renee were discounted 18-25%. Dior was not discounted, and its US site sold out online by 30 Nov.
- **Premium brands lean on minis.** 4 of Clarins' 24 items are full-size, against 10 of 24 for Revolution (which also adds 6 accessories).
- **Pricing differs by market.** Dior's price is within about 2% across the UK, France and the US. Clarins' list price is roughly 12-18% lower in Ireland than in the UK.

### Recommendation (hypotheses to test)

1. Choose a value-led lane (about 2x claimed worth, roughly INR 200-700 per item) unless the brand has luxury equity.
2. Use a few full-size heroes (3-4) and fill the rest with minis.
3. Price for a 20-25% Nov-Dec markdown.
4. Launch in early autumn.

## Dashboard

| Page | What it shows |
|---|---|
| Value & Pricing | Claimed value vs price (scatter, log scale), price per item, average discount by brand |
| Contents | Category mix per calendar; full-size vs mini vs accessory counts |
| Markets & Availability | List price by market; table of dated price, discount and stock observations |

Screenshots: `screenshots/page1_value_pricing.png`, `screenshots/page2_contents.png`, `screenshots/page3_markets.png`

## Repository structure

```
advent-calendar-analysis/
├── data/
│   └── advent_calendar_data_v1.xlsx     # data model: 3 tables + FX + summary + dictionary + sources
├── dashboard/
│   └── advent_calendar_dashboard.pbix   # Power BI report (3 pages)
├── screenshots/
├── reports/
│   └── executive_summary.pdf            # one-page summary
└── README.md
```

## Data model

| Sheet | Grain | Rows |
|---|---|---|
| `dim_calendar` | One calendar in one market | 12 |
| `fact_products` | One item inside a calendar | 94 |
| `fact_price_log` | One dated price / stock observation | 13 |
| `fx_rates` | INR conversion assumptions | 4 |

Tables are linked on `calendar_id`. `dim_calendar` holds calculated columns (INR conversion, discount %, claimed-value multiples, price per item, full-size share). Full definitions are in the `data_dictionary` sheet and every source URL in the `sources` sheet.

## Method

1. Selected four brands spanning budget, mass, premium and luxury tiers.
2. Collected price, discount, claimed worth, contents and stock status per calendar and market.
3. Cleaned and structured the data into an Excel data model with documented assumptions.
4. Loaded it into Power BI with Power Query, defined measures in DAX (price per item, value multiple, average discount) and built three report pages.

## Data quality and disclosure

The data was gathered through **AI-assisted web retrieval** from brand pages, retailers and articles. It has **not been manually verified line by line**.

- Prices, discounts and stock status are **indicative snapshots**. Several come from cached pages with unknown snapshot dates (flagged in `price_date_basis` and `snapshot_date_known`).
- "Claimed worth" is brand-, retailer- or third-party-stated and is not independently verified. Dior's is a third-party estimate; Renee's is the brand MRP of the set.
- Exchange rates are approximate assumptions (`fx_rates`, yellow cells), not data from a single dated source.
- Item-level full/mini classification is only stated by sources for Clarins and (as totals) Revolution. Dior's "mini" labels are inferred from listed sizes.
- Dior's US price differs across sources (USD 800 used; one article cited USD 660).

This project demonstrates the analytical approach (value-for-money modelling, discount behaviour, cross-market pricing, dashboarding), not audited market figures.

## Limitations

- No real sales data is publicly available. Price, discount depth and sell-out status are proxies for demand.
- Small sample: 5 core calendars and 12 listings in total.
- A single snapshot in time, with a short price history.

## Next steps (v2)

- Verify prices against live pages and build a dated daily price and stock tracker through to post-Christmas clearance.
- Add Google Trends data for search-demand seasonality.
- Add review and sentiment analysis.
- Extend to a Germany vs UK vs India comparison.
- Replace assumed exchange rates with a dated rate source.

## How to reproduce

1. Open `data/advent_calendar_data_v1.xlsx`.
2. Open `dashboard/advent_calendar_dashboard.pbix` in Power BI Desktop, then **Home > Transform data > Data source settings** to point to the Excel file if the path has changed.
3. Update `fx_rates` in Excel, save, and press **Refresh** in Power BI.

## Author
[ Ayushi ]
