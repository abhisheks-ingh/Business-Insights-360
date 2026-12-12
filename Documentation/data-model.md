# Data Model Inventory

## Overview
The report's model screenshot and existing project notes identify descriptive dimensions and business fact tables. This page records the visible table inventory without guessing at unverified relationships or table grain.

## Descriptive dimensions

| Table | Likely analytical role |
|---|---|
| `dim_product` | Product attributes used to group product performance |
| `dim_customer` | Customer attributes used to analyze customer performance |
| `dim_date` | Calendar/fiscal attributes used for time filtering |
| `dim_market` | Market and geographic attributes |

The precise columns and hierarchies should be checked in the Power BI model.

## Business tables

| Table | Subject indicated by its name |
|---|---|
| `fact_actual_estimates` | Actual and estimated business results |
| `fact_forecast_monthly` | Monthly forecast values |
| `post_invoice_deductions` | Post-invoice deductions |
| `manufacturing_cost` | Manufacturing costs |
| `freight_cost` | Freight costs |
| `operational_expenses` | Operating expenses |
| `marketshare` | Market-share information |

These descriptions are an inventory, not a verified data dictionary. Confirm each table's columns, business definition, granularity and source in the PBIX.

## Relationship and validation checklist
Before publishing a formal schema, inspect Model view in Power BI Desktop and record:

- Primary/business keys for each dimension.
- Foreign keys in each fact table.
- Relationship cardinality and filter direction.
- Whether dimension keys are unique and whether unknown members exist.
- The row-level grain of every fact table.
- Date relationships, including active and inactive date paths.
- Whether measures use the intended date relationship and filter context.
- Any many-to-many relationships or bridge tables.

Do not infer a star schema, one-to-many cardinality or single-direction filtering solely from table names.

## Suggested model documentation table

| Fact table | Grain | Dimension keys | Measures | Source |
|---|---|---|---|---|
| fact_actual_estimates | To be verified | To be verified | To be verified | To be verified |
| fact_forecast_monthly | To be verified | To be verified | To be verified | To be verified |
| post_invoice_deductions | To be verified | To be verified | To be verified | To be verified |
| manufacturing_cost | To be verified | To be verified | To be verified | To be verified |
| freight_cost | To be verified | To be verified | To be verified | To be verified |
| operational_expenses | To be verified | To be verified | To be verified | To be verified |
| marketshare | To be verified | To be verified | To be verified | To be verified |

Fill this table only after inspecting the actual model and source documentation.
