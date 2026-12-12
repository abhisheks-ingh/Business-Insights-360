# Business Insights 360 | Power BI Portfolio Project

An interactive Power BI business intelligence report that brings executive, finance, sales, marketing and supply-chain performance into one reporting experience.

## Project overview

Business Insights 360 helps stakeholders explore business performance across multiple functions, then investigate results by region, market, customer, product, segment and fiscal period.

## Dashboard pages

| Page | Focus |
|---|---|
| Executive View | Net sales, gross margin, net profit, forecast accuracy, division/channel mix, market share and trends |
| Finance View | Profit & Loss, invoice deductions, COGS, gross margin, operating expenses and net profit |
| Sales View | Customer and product performance, sales and profitability |
| Marketing View | Segment, region, market and customer performance |
| Supply Chain View | Forecast accuracy, net error, absolute error and inventory-risk indicators |

## Dashboard previews

Upload the screenshots you shared into a `Dashboard/` folder using these filenames, then uncomment the image links.

- `Dashboard/executive-view.png`
- `Dashboard/finance-view.png`
- `Dashboard/sales-view.png`
- `Dashboard/marketing-view.png`
- `Dashboard/supply-chain-view.png`
- `Dashboard/data-model.png`

<!--
![Executive View](Dashboard/executive-view.png)
![Finance View](Dashboard/finance-view.png)
![Sales View](Dashboard/sales-view.png)
![Marketing View](Dashboard/marketing-view.png)
![Supply Chain View](Dashboard/supply-chain-view.png)
![Data Model](Dashboard/data-model.png)
-->

## Example KPI snapshot

The supplied Executive View screenshot, with **2022 Est** selected, displays:

| KPI | Displayed value |
|---|---:|
| Net Sales | $3.74bn |
| Gross Margin | 38.08% |
| Net Profit | -13.98% |
| Forecast Accuracy | 81.17% |

These are values from the screenshot's selected filters and reporting context, not live or current company results.

## Key capabilities

- Cross-functional reporting across five business areas.
- KPI cards with benchmark and prior-year comparisons.
- Fiscal year, quarter, YTD/YTG and business-dimension filtering.
- Revenue mix by division and channel.
- Customer, product, region and segment analysis.
- Forecast accuracy, net error, absolute error and risk analysis.
- Trend charts, tables, KPI cards, donut charts and performance matrices.

## Data model

The model screenshot shows descriptive tables such as `dim_product`, `dim_customer`, `dim_date` and `dim_market`, along with business tables including `fact_actual_estimates`, `fact_forecast_monthly`, `post_invoice_deductions`, `manufacturing_cost`, `freight_cost`, `operational_expenses` and `marketshare`.

See [Documentation/data-model.md](Documentation/data-model.md) for a screenshot-based inventory. Exact relationship cardinalities, filter directions and fact-table grain should be verified in Power BI before describing them in detail.

## Tools and skills shown

- Microsoft Power BI report design and interactive navigation.
- Data modelling across multiple business tables and descriptive dimensions.
- DAX measures are represented in the report's measure table.
- Business analysis and KPI-oriented reporting.
- Data visualization using KPI cards, trend charts, tables and performance matrices.

Only add SQL, Power Query, Python or other tools if you personally used them and can explain your work.

## Repository contents

```text
Business-Insights-360/
├── README.md
└── Documentation/
    ├── project-overview.md
    ├── data-model.md
    ├── kpi-glossary.md
    └── insights-and-interview-notes.md
```

## How to explore

1. Open the report in Power BI Desktop or use the published report link supplied with the project.
2. Start with Executive View for the overall performance snapshot.
3. Apply slicers for region, market, customer, segment/category, fiscal year or quarter.
4. Move to Finance, Sales, Marketing or Supply Chain to investigate the selected view.

## Important notes

- Several screenshots show **2022 Est** selected; don't present these values as current results.
- The report information page says monetary values are displayed in dollars and millions. One screenshot appears to show a rupee symbol, so standardize and verify currency formatting before publishing.
- The information page describes system data as actuals, forecasts and historical forecasts; non-system data includes targets, operational expenses and market-share data refreshed upon request.
- The screenshots do not establish exact DAX formulas, source-system lineage or full refresh implementation. Document those only after checking the PBIX.
- Publish the PBIX, screenshots and underlying data only if you have permission and they contain no confidential or personal information.

## Author

[abhisheks-ingh](https://github.com/abhisheks-ingh)
