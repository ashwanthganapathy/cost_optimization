# Project 2: Raw Material Cost Optimization & Forecasting System

## Overview
This project implements an end-to-end workflow for monitoring raw material availability, forecasting usage, and optimizing procurement costs. It is designed to help procurement teams make data-driven decisions.

## Key Features
- **Inventory Monitoring**: Tracking current stock levels and reorder points.
- **Demand Forecasting**: Using time-series models (ARIMA/Prophet) to predict future material needs.
- **Cost Optimization**: Analyzing vendor rates and purchase timing to minimize costs.

## Data Sources
- `data/inventory.csv`: Historical inventory levels and consumption.
- `data/vendor_rates.csv`: Historical pricing from multiple vendors.

## Models
- **Forecasting**: Implemented in Python (Jupyter Notebook) using `statsmodels` or `prophet`.
- **Optimization**: Logic to select the best vendor based on forecasted demand and current rates.

## Reports
- `reports/`: Templates for Power BI/Excel dashboards showing availability and purchasing strategies.
