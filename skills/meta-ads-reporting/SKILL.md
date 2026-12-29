---
name: meta-ads-reporting
description: Answer questions about Meta ads performance on Facebook and Instagram - spend, ROAS, purchases, leads, CTR, CPC, reach and frequency, by campaign, ad, age, gender, region, placement or date, and comparisons between periods. Use when the user asks how their Meta ads, Facebook ads or Instagram ads are doing, or for a Meta ads report.
---

# Meta Ads reporting

1. Find the account: `list_accounts(query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the numbers in one `query_data` call: `metrics`, `dimensions`, `date_range`. Add the `account_currency` dimension so the answer carries its currency. One query usually answers the question.
3. Answer with the figure first, then the reading. Name the period, the currency and, for ROAS or conversions, the attribution used.

## Pick the fields

Names work with or without the `facebook_ads_` prefix.

| The user says | Field |
|---|---|
| spend, gasto, amount spent | `spend` (never `amount_spent`: that is the account's lifetime total) |
| clicks to the site, cost per link click | `inline_link_clicks`, `cost_per_inline_link_click` |
| currency of the amounts | `account_currency` (dimension) |
| ROAS | `purchase_roas_purchase` |
| Facebook vs Instagram | `publisher_platform` |
| Reels, Stories, Feed | `platform_position` together with `publisher_platform` |
| state, department, city | `region`: Meta offers no city breakdown, so say it |
| mobile vs desktop | `device_platform` |

## Breakdowns

One query takes breakdowns from a single family: age + gender, country, region, placement, or device. Region with age, or country with age, is refused by Meta. Tell the user that crossing does not exist, then run one query per family and show both tables.

## Dates

`{"preset": "last_30_days"}` or `{"from": "2025-01-01", "to": "2025-06-30"}`. For a monthly view use the `month` dimension, with a range inside one year. Days or months without a row had no spend: they are not missing data, and there is no need to check them again by day.

## When a query fails

Retry the same query once: some failures are momentary. If it fails again, remove the last metric or breakdown you added. Only when plain `spend` also fails is the connection the likely cause: say that and offer to reconnect the account.

## Calculate from totals

Ratios of a group come from its totals: CTR = clicks / impressions, CPC = spend / clicks, ROAS = purchase value / spend. Never average the ratios of the rows. Reach cannot be added across rows or days.

## More detail

- `references/query-planning.md`: When the user asks for Meta Ads numbers ('how is my Facebook/Instagram Ads spend', 'show my ROAS', 'break down by age / placement'), plan the data query through Porter be
- `references/breakdowns.md`: The five field-combination rules the facebook-ads tap enforces on query_data and that the MCP schema does not show
- `references/roas.md`: Meta exposes 21 ROAS fields, not one
- `references/attribution-windows.md`: Every Meta conversion metric (purchases, leads, pixel events, conversion values, ROAS) has one field per attribution window
- `references/fields-and-formats.md`: Translating what a user asks for into facebook-ads field names when the mapping is not obvious ('by city' has no city breakdown, 'by state' is region, 'Reels vs Feed' is
- `references/examples.md`: Ready-to-adapt query_data calls for the common Meta Ads asks

## Checklist

- **Before:** Ask for the account, objective, conversion event and reporting dates if unclear. Use complete days in the account time zone. Fetch spend, impressions, link clicks, selected results and attributed purchase value at one requested level. Fetch reach separately at the report level.
- **During:** Calculate link CTR as link clicks / impressions, CPC as spend / link clicks, CPM as 1000 × spend / impressions and cost per result as spend / results. Use totals for ratios. Never sum reach across rows.
- **Answer:** Return a totals row and a table sorted by spend, with dates, currency, attribution setting and missing fields. For a live interactive report use meta-ads-dashboard.
