# KPI Glossary

This glossary explains common business meanings for the KPIs named in the report. It is not a substitute for the report's DAX definitions. Confirm each formula, unit, sign convention, date basis and aggregation in Power BI before treating it as the project's official metric definition.

| KPI | Common business interpretation | Validation needed |
|---|---|---|
| Net Sales | Sales revenue after applicable sales deductions/adjustments | Confirm included deductions, returns, taxes and currency |
| Gross Margin | Gross profit expressed as a percentage of net sales | Confirm gross-profit components and calculation |
| Net Profit | Profit remaining after applicable costs and expenses; the report may display this as an amount or percentage | Confirm whether the visual shows a value, margin or variance |
| Forecast Accuracy | A measure of how closely forecast values match actual results | Confirm formula, aggregation and treatment of zero/negative actuals |
| Net Error | Signed difference between forecast and actual, or the reverse | Confirm subtraction order and sign convention |
| Absolute Error | Magnitude of forecast error without its positive/negative direction | Confirm aggregation and whether it is normalized |
| COGS | Cost of goods sold associated with the sales being analyzed | Confirm included manufacturing, freight and other costs |
| Operating Expenses | Operating costs outside the report's defined COGS grouping | Confirm expense categories and allocation rules |
| Market Share | A business's share of a defined market, usually based on its sales divided by total market sales | Confirm market definition, competitor coverage and time period |

## Reading KPI cards responsibly
- Check the selected fiscal year, quarter and YTD/YTG context.
- Check all active market, region, customer, product and segment filters.
- Read the unit: currency, thousands/millions/billions, percentage or index.
- Distinguish an absolute value from a year-over-year change or variance.
- Check whether a negative value represents a loss, an unfavorable variance or a sign convention.
- Compare metrics only when their filters, periods and definitions match.

## Screenshot snapshot
The repository README records one Executive View screenshot context with **2022 Est** selected:

| KPI | Screenshot value |
|---|---:|
| Net Sales | $3.74bn |
| Gross Margin | 38.08% |
| Net Profit | -13.98% |
| Forecast Accuracy | 81.17% |

These figures are included only to describe the supplied screenshot. They are not live results, forecasts for the current year or independently validated calculations.
