
***

# Inventory Management Analysis for APSRTC

## Project Overview
This repository provides a comprehensive data-driven inventory management analysis for the Andhra Pradesh State Road Transport Corporation (APSRTC). 
It combines classic ABC classification with seasonal demand forecasting using the SARIMA model to deliver actionable insights for optimal inventory planning and control.

***

## Features

- **ABC Analysis**: Classifies inventory items into categories A, B, and C by annual consumption value, helping identify the most critical spare parts for focused management.
- **Seasonal Demand Forecasting (SARIMA)**: Captures and predicts inventory demand trends and seasonality using the SARIMA model, enabling data-backed forecasting for procurement and stock decisions.
- **Visual Analytics**: Includes Pareto charts, value distribution, forecast plots, and prioritized item lists for enhanced interpretability.
- **Ready-to-use Jupyter Notebooks**: Step-by-step analysis and modeling in reproducible Python notebooks for each major component.

***

## Repository Structure

```
|-- ABC_Analysis_RTC.ipynb         # Notebook for ABC categorization, Pareto analysis, and value prioritization.
|-- rtc-inventory-forecasting.ipynb # Notebook for seasonal inventory forecasting using SARIMA.
|-- data/                           # (Recommended) Directory for inventory datasets.
|-- results/                        # (Recommended) Directory for analysis outputs and plots.
|-- README.md                       # Documentation and guidelines.
```

***

## Methodology

### ABC Analysis
- Calculates each item's annual consumption value (using stock quantities and unit costs).
- Sorts and classifies items as:
  - **A:** Top ~80% of value (high-priority)
  - **B:** Next ~15% (medium-priority)
  - **C:** Remaining ~5% (low-priority)
- Identifies high-value and high-impact inventory for focused management.

### SARIMA-Based Forecasting
- Performs data preprocessing for time series (dates, quantities, missing value imputation).
- Fits a SARIMA $$(p, d, q) \times (P, D, Q, s)$$ model on historical inventory consumption.[1]
- Evaluates forecast accuracy (e.g., RMSE), generates 12-period demand predictions, and visualizes forecast outcomes.

***









***

## License
This project is intended for educational and operational research use. Please cite APSRTC data sources and original authors when reusing code or methodology.

***

## Contact
Kiranmai Vulisetti for collaboration or more information at kiranmaivulisetti@gmail.com.


