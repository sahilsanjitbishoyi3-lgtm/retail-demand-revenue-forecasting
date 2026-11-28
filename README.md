# Intelligent Retail Demand & Revenue Forecasting

An end-to-end retail analytics and machine-learning project exploring sales patterns, forecasting demand, estimating revenue, evaluating models, and communicating insights through an interactive Looker Studio dashboard.

## Project at a glance

- **Domain:** Retail analytics, time-series forecasting, business intelligence
- **Level:** Advanced analytics / machine-learning portfolio project
- **Tools:** Python, Google Colab/Jupyter, NumPy, Pandas, Matplotlib, Seaborn, Google Sheets, Looker Studio
- **Dataset:** M5 retail dataset — subset of 100 products from store CA_1
- **Dashboard:** [Open Looker Studio report](https://datastudio.google.com/reporting/120fa877-31ef-4502-a50f-3e14cdf6afd4)

## Business problem

Retailers need estimates of future product demand to support stock planning and revenue expectations. This project builds an analytical workflow around historical sales, calendar, and price data, compares forecasting models, and presents results in a dashboard.

## Objectives

1. Prepare and join sales, calendar, and pricing data.
2. Explore historical demand and revenue trends.
3. Engineer time-series and price-related features.
4. Train and compare forecasting approaches.
5. Produce demand and revenue estimates.
6. Analyze model performance, feature importance, and product-level errors.
7. Export results and present business insights through BI.

## Dataset and scope

Dataset components used:
- `sales_train_validation.csv`
- `calendar.csv`
- `sell_prices.csv`

**Scope note:** This project uses a subset of 100 products from one store (CA_1), not the full M5 dataset. Conclusions are limited to this subset and analysis period.

## Workflow

1. **Data preparation:** Load, clean, and join the sales, calendar, and price tables.
2. **Exploratory analysis:** Analyze demand/revenue trends and product/category patterns.
3. **Feature engineering:** Build calendar, rolling-demand, and price-related features as implemented in the notebook.
4. **Modeling:** Train forecasting models and compare validation/test results.
5. **Forecasting:** Generate product-level demand and derived revenue predictions.
6. **Diagnostics:** Review model comparison, feature importance, and product errors.
7. **Business intelligence:** Export analysis tables and build an interactive dashboard.

## Notebook and outputs

- [Open the Jupyter/Colab notebook](./Intelligent_Retail_Demand_Revenue_Forecasting.ipynb)
- [Download exported CSV outputs (ZIP)](./retail_forecasting_project_outputs.zip)
- [Read the detailed project report](./docs/PROJECT_REPORT.md)

## Dashboard

The report contains:
- Actual Units and Forecast Units KPI cards
- Actual Revenue and Forecast Revenue KPI cards
- Actual vs Forecast Daily Demand line chart
- Monthly Revenue Trend
- Revenue by Category
- Demand Risk Distribution
- Date-range control and category filter

[**Open the interactive dashboard**](https://datastudio.google.com/reporting/120fa877-31ef-4502-a50f-3e14cdf6afd4)

## Dashboard KPI snapshot

Recorded initial dashboard values (filter- and date-dependent):

| KPI | Value |
|---|---:|
| Actual Units | 35,106 |
| Forecast Units | 35,257.77 |
| Actual Revenue | 134,368.97 |
| Forecast Revenue | 135,566.17 |

These are a report snapshot for the selected subset/period, not results for the complete M5 dataset.

## Generated analysis outputs

The notebook workflow generates:
- `forecast_output.csv`
- `product_performance.csv`
- `store_performance.csv`
- `monthly_performance.csv`
- `validation_model_comparison.csv`
- `test_model_comparison.csv`
- `feature_importance.csv`
- `test_product_errors.csv`
- `final_model_summary.csv`

The exported CSV results are available in the repository as a ZIP archive: [Download outputs ZIP](./retail_forecasting_project_outputs.zip).

## Technology stack

| Purpose | Technology |
|---|---|
| Programming | Python |
| Data preparation | Pandas, NumPy |
| Visualization / EDA | Matplotlib, Seaborn |
| ML workflow | Python forecasting/model evaluation workflow |
| Notebook environment | Google Colab / Jupyter |
| Dashboard | Google Sheets, Looker Studio |

## Current repository status

The repository now contains the Colab notebook, project documentation, and exported analysis-output ZIP. The original M5 source dataset files are not bundled; see the notebook for workflow details and dataset requirements.

## Limitations

- Subset of 100 products at store CA_1, not the full M5 dataset.
- Forecast accuracy depends on the time window, features, and validation design.
- Dashboard KPIs change with date/category filters.
- Demand-risk labels are analytical indicators and are not guaranteed stockout predictions.
- This is a portfolio analytics project, not a deployed live forecasting service.

## Future improvements

- Add reproducible setup/run instructions and verify notebook execution from a clean runtime.
- Document model names and exact metrics from notebook outputs.
- Expand to additional products, stores, and departments.
- Explore inventory constraints, stockout-aware forecasting, and automated refresh.
- Add dashboard screenshots and concise business recommendations.

## Portfolio summary

Built an end-to-end retail forecasting and analytics workflow with data preparation, feature engineering, model comparison, demand/revenue estimates, error analysis, and a Looker Studio dashboard.

Dataset usage and attribution should follow the dataset provider's terms.
