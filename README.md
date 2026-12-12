# Business Insights 360

An interactive Power BI business intelligence report that brings executive, finance, sales, marketing, supply-chain and support performance into one reporting experience.

## Live interactive report

**[Open the Business Insights 360 Power BI dashboard](https://app.powerbi.com/view?r=eyJrIjoiZmM0NTRiMDMtZDM3OC00ZDkwLWI3NTMtNGFlNDgwNzI4MWU1IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9)**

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

See [Documentation/data-model.md](Documentation/data-model.md) for the table inventory.

## Example KPI snapshot

Executive View with **2022 Est** selected:

| KPI | Value |
|---|---:|
| Net Sales | $3.74bn |
| Gross Margin | 38.08% |
| Net Profit | -13.98% |
| Forecast Accuracy | 81.17% |

These values reflect the selected filters and reporting period.

## Key capabilities

- Cross-functional reporting across business areas.
- KPI cards with benchmark and prior-year comparisons.
- Fiscal year, quarter, YTD/YTG and business-dimension filtering.
- Revenue mix by division and channel.
- Customer, product, region and segment analysis.
- Forecast accuracy, net error, absolute error and risk analysis.
- Trend charts, tables, KPI cards, donut charts and performance matrices.

## Tools and skills

- **SQL and Excel:** data sources for import.
- **Power Query:** data transformation.
- **Power BI:** data modelling, DAX measures, report design and interactive navigation.
- **Analysis:** KPI-based business reporting with trend charts, tables and performance matrices.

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
│   └── kpi-glossary.md
├── .gitignore
└── README.md
```

## Documentation

- [Project overview](Documentation/project-overview.md)
- [Data model inventory](Documentation/data-model.md)
- [KPI glossary](Documentation/kpi-glossary.md)

## How to explore

1. Open the [live Power BI report](https://app.powerbi.com/view?r=eyJrIjoiZmM0NTRiMDMtZDM3OC00ZDkwLWI3NTMtNGFlNDgwNzI4MWU1IiwidCI6ImM2ZTU0OWIzLTVmNDUtNDAzMi1hYWU5LWQ0MjQ0ZGM1YjJjNCJ9).
2. Start with Executive View for the overall performance snapshot.
3. Apply slicers for region, market, customer, segment/category, fiscal year or quarter.
4. Move between the functional report pages to investigate the selected view.

## Author

[abhisheks-ingh](https://github.com/abhisheks-ingh)
