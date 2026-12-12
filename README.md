# Business Insights 360 | Power BI Portfolio Project

An interactive Power BI business intelligence report that brings executive, finance, sales, marketing, supply-chain and support performance into one reporting experience.

## Live interactive report

**[Open the Business Insights 360 Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiZmM0NTRiMDMtZDM3OC00ZDkwLWI3NTMtNGFlNDgwNzI4MWU1IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)**

> **Public-access reminder:** This is a Power BI “view” link. If it was created using Publish to web, anyone on the internet may be able to view and share the report without signing in. Only keep it here if the report contains no private, confidential or personal information and you have permission to publish its data. See [Microsoft's Publish to web guidance](https://learn.microsoft.com/en-us/power-bi/collaborate-share/service-publish-to-web).

> **Project status:** Portfolio documentation and dashboard screenshots are published. The screenshots represent the report at the filters and reporting period shown; they are not live business results.

## Dashboard at a glance

Business Insights 360 helps stakeholders explore performance across business functions and investigate results by region, market, customer, product, segment and fiscal period.

### Report navigation

![Report home page](Dashboard/home.png)

![Report information page](Dashboard/info.png)

## Dashboard pages

### Executive View
A consolidated overview of business performance, including net sales, gross margin, net profit, forecast accuracy, division/channel mix and trends.

![Executive dashboard](Dashboard/executive-view.png)

### Finance View
Profit and Loss analysis, invoice deductions, cost of goods sold, gross margin, operating expenses and net profit.

![Finance dashboard](Dashboard/finance-view.png)

### Sales View
Customer and product performance, sales contribution and profitability.

![Sales dashboard](Dashboard/sales-view.png)

### Marketing View
Performance analysis across segments, regions, markets and customers.

![Marketing dashboard](Dashboard/marketing-view.png)

### Supply Chain View
Forecast accuracy, net error, absolute error and inventory-risk indicators.

![Supply chain dashboard](Dashboard/Supply-chain-view.png)

### Support View
Support-related reporting available in the project.

![Support dashboard](Dashboard/support-view.png)

## Data model

The model screenshot shows descriptive tables such as `dim_product`, `dim_customer`, `dim_date` and `dim_market`, along with business tables including `fact_actual_estimates`, `fact_forecast_monthly`, `post_invoice_deductions`, `manufacturing_cost`, `freight_cost`, `operational_expenses` and `marketshare`.

![Power BI data model](Dashboard/data-model.png)

See [Documentation/data-model.md](Documentation/data-model.md) for a screenshot-based table inventory. Exact relationship cardinalities, filter directions and fact-table grain should be verified in Power BI before describing them in detail.

## Example KPI snapshot

The supplied Executive View screenshot, with **2022 Est** selected, displays:

| KPI | Displayed value |
|---|---:|
| Net Sales | $3.74bn |
| Gross Margin | 38.08% |
| Net Profit | -13.98% |
| Forecast Accuracy | 81.17% |

These are values visible in the screenshot under its selected filters and reporting context, not current or live company results.

## Key capabilities

- Cross-functional reporting across business areas.
- KPI cards with benchmark and prior-year comparisons.
- Fiscal year, quarter, YTD/YTG and business-dimension filtering.
- Revenue mix by division and channel.
- Customer, product, region and segment analysis.
- Forecast accuracy, net error, absolute error and risk analysis.
- Trend charts, tables, KPI cards, donut charts and performance matrices.

## Tools and skills demonstrated

- Microsoft Power BI report design and interactive navigation.
- Data modelling across business tables and descriptive dimensions.
- DAX measures represented in the report's measure table.
- Business analysis and KPI-oriented reporting.
- Data visualization with KPI cards, trend charts, tables and performance matrices.

Only list SQL, Power Query, Python or other tools if they were personally used in this project and can be explained.

## Repository structure

```text
Business-Insights-360/
├── Dashboard/
│   ├── data-model.png
│   ├── executive-view.png
│   ├── finance-view.png
│   ├── home.png
│   ├── info.png
│   ├── marketing-view.png
│   ├── sales-view.png
│   ├── support-view.png
│   └── Supply-chain-view.png
├── Documentation/
│   ├── project-overview.md
│   ├── data-model.md
│   ├── kpi-glossary.md
│   └── insights-and-interview-notes.md
├── .gitignore
└── README.md
```

## Documentation

- [Project overview](Documentation/project-overview.md)
- [Data model inventory](Documentation/data-model.md)
- [KPI glossary](Documentation/kpi-glossary.md)
- [Insights and interview notes](Documentation/insights-and-interview-notes.md)

## How to explore

1. Open the [live Power BI report](https://app.powerbi.com/view?r=eyJrIjoiZmM0NTRiMDMtZDM3OC00ZDkwLWI3NTMtNGFlNDgwNzI4MWU1IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9).
2. Start with Executive View for the overall performance snapshot.
3. Apply slicers for region, market, customer, segment/category, fiscal year or quarter.
4. Move between the functional report pages to investigate the selected view.

## Notes and limitations

- Several screenshots show **2022 Est** selected. Do not present those values as current results.
- The report information page says monetary values are displayed in dollars and millions. One screenshot appears to show a rupee symbol; standardize and verify currency formatting before presenting the report.
- The information page describes system data as actuals, forecasts and historical forecasts; non-system data includes targets, operational expenses and market-share data refreshed upon request.
- Screenshots alone do not establish exact DAX formulas, source-system lineage, refresh implementation or all model relationships. Verify these in the PBIX before documenting them as facts.
- Share the PBIX, source data or published report only when you have permission and they contain no confidential or personal information.

## Author

[abhisheks-ingh](https://github.com/abhisheks-ingh)
