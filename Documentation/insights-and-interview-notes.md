# Insights and Interview Notes

## How to present the project
Business Insights 360 is a multi-function Power BI report that brings executive, finance, sales, marketing and supply-chain views together. Its value is the ability to move from summary KPIs to business-dimension analysis using a consistent reporting experience.

A clear walkthrough:
1. Start with the Executive View and explain the purpose of the headline KPIs.
2. Demonstrate how fiscal and business filters change the reporting context.
3. Move to Finance to discuss revenue, costs and profitability.
4. Use Sales and Marketing to explore customer, product, market and segment performance.
5. Finish with Supply Chain to explain forecast accuracy and error indicators.

## Evidence-based observations
The README documents a screenshot with **2022 Est** selected. In that specific context, it shows Net Sales of **$3.74bn**, Gross Margin of **38.08%**, Net Profit of **-13.98%** and Forecast Accuracy of **81.17%**.

Safe interpretation:
- The screenshot demonstrates how several headline KPIs are presented together.
- The displayed net-profit figure is negative; the exact meaning should be checked against the measure definition and formatting.
- Forecast Accuracy is shown as a percentage; the formula and aggregation need to be confirmed in the model.

Do not claim a cause for a KPI result, identify a best/worst market, or describe a trend unless you have checked the underlying visuals and data under clearly stated filters.

## Interview preparation

### What business problem does the report address?
It consolidates multiple functional views into one report so stakeholders can explore performance without treating finance, sales, marketing and supply chain as isolated topics.

### Who could use it?
Executives and functional teams who need a common view of performance and the ability to investigate results by time period and business dimensions.

### What is the role of the data model?
Dimensions provide descriptive context for analysis, while business tables contain values used by report measures. The actual relationships and table grain should be demonstrated in Model view rather than assumed from table names.

### How would you validate a KPI?
I would inspect its DAX measure, confirm the business definition and units, check the date and filter context, then reconcile a sample result with an independently calculated value or trusted source.

### What would you improve next?
- Add verified screenshots for every report page and the model.
- Document measure definitions and the data dictionary from the PBIX.
- Record source lineage, refresh behavior and data-quality checks.
- Add a concise business finding for each page, supported by a named filter context and evidence.
- Verify currency and number formatting consistently across pages.

## Personal contribution reminder
Use first-person statements only for work you personally completed and can explain. Replace generic descriptions with specific examples from your own process. Do not claim ownership of data engineering, SQL, DAX, ETL or business recommendations unless you can demonstrate them.
