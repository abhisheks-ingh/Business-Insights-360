# Data Model Inventory

## Overview
The model combines descriptive dimension tables with business fact tables.

## Descriptive dimensions

| Table | Role |
|---|---|
| `dim_product` | Product attributes used to group product performance |
| `dim_customer` | Customer attributes used to analyze customer performance |
| `dim_date` | Calendar/fiscal attributes used for time filtering |
| `dim_market` | Market and geographic attributes |

## Business tables

| Table | Content |
|---|---|
| `fact_actual_estimates` | Actual and estimated business results |
| `fact_forecast_monthly` | Monthly forecast values |
| `post_invoice_deductions` | Post-invoice deductions |
| `manufacturing_cost` | Manufacturing costs |
| `freight_cost` | Freight costs |
| `operational_expenses` | Operating expenses |
| `marketshare` | Market-share information |
