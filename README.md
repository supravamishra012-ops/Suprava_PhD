# Vehicle Category Ownership Forecasting and Growth Analysis

## Overview
This project performs end-to-end vehicle ownership analysis and forecasting for India at national, state, and district levels.

The workflow includes:
- Data aggregation and preprocessing
- Vehicle class grouping
- Historical descriptive statistics
- CAGR and growth analysis
- District-level growth assessment
- Choropleth mapping preparation
- SARIMA-LSTM hybrid forecasting
- Future projection analysis (2025–2050)

## Vehicle Categories
- Freight
- Private
- Public

## Methodology

### Data Preparation
1. Load vehicle ownership dataset.
2. Group vehicle classes into freight, public, and private.
3. Create historical and forecast datasets.
4. Convert wide-format monthly data into long format.

### Historical Analysis
- Descriptive statistics
- State-wise summaries
- CAGR calculations
- National and district growth assessment

### Spatial Analysis
- District GeoJSON download
- Choropleth map preparation

### Forecasting
Hybrid forecasting framework:
1. SARIMA captures trend and seasonality.
2. LSTM models SARIMA residuals.
3. Hybrid forecast combines both outputs.

### Outputs
- Aggregated datasets
- Growth summaries
- State-wise statistics
- District-wise CAGR results
- Hybrid forecasts
- Projection summaries

## Folder Structure

```text
project/
│
├── Input/
├── Output/
│   ├── Historical Data/
│   └── Forecasts/
├── batches/
├── Step_wise_prediction_modelling.py
├── README.md
└── requirements.txt
```

## Installation

```bash
pip install -r requirements.txt
```

## Run

```bash
python Step_wise_prediction_modelling.py
```

## Main Libraries
- pandas
- numpy
- matplotlib
- statsmodels
- scikit-learn
- tensorflow
- tqdm
- requests
