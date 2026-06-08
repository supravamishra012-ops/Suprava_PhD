# Spatiotemporal Forecasting and Clustering of Vehicle Ownership in India (2001–2050)

## Journal Publication

**Mishra, S. & Pani, A. (2026)**  
*Spatiotemporal forecasting and clustering of vehicle ownership in India: Mapping the future of personal, shared, and freight mobility (2001–2050)*  
Published in **Journal of Transport Geography**.

## Abstract

This repository accompanies the published research on district-level vehicle ownership forecasting in India. The study develops a nationwide forecasting framework using vehicle registration records from 1,324 Regional Transport Offices (RTOs), aggregated to 709 districts, covering the period 2001–2024.

Five forecasting approaches are integrated through a rule-based model selection framework:

- Prophet
- Holt-Winters
- XGBoost
- Compound Annual Growth Rate (CAGR)
- Flat Growth

Forecasts are generated for 2025–2050 and combined with:

- HDBSCAN clustering
- UMAP dimensionality reduction
- Spatial typology analysis

The framework identifies long-term mobility transitions across:

1. Personal Motorised Mobility
2. Freight and Goods Movement
3. Shared Passenger Transport
   - Commercial Shared Vehicles
   - Government-operated Transit Vehicles
   - Special-purpose Shared Vehicles

## Research Objectives

- Forecast district-level vehicle ownership growth across India.
- Develop category-specific forecasting models for freight, personal, and shared mobility.
- Identify spatial clusters with similar growth trajectories.
- Support transport planning, freight corridor development, and low-carbon mobility strategies.

## Dataset

Source: VAHAN Database (Ministry of Road Transport and Highways, Government of India)

Coverage:

- 1,324 Regional Transport Offices
- 709 Districts
- January 2001 – December 2024
- Monthly vehicle registration records

## Methodological Framework

### Data Processing
- Vehicle registration extraction and aggregation
- RTO-to-district spatial harmonisation
- Vehicle category classification

### Forecasting Framework
Rule-based model selection using:

- History length
- Trend strength
- Seasonality
- Registration variability

### Forecast Horizon
- Historical Period: 2001–2024
- Forecast Period: 2025–2050

### Spatial Analytics
- CAGR estimation
- UMAP dimensionality reduction
- HDBSCAN clustering
- Mobility archetype identification

## Key Findings

### Historical Growth (2001–2024)

| Category | Annual Growth |
|----------|---------------|
| Freight Fleet | 6.8% |
| Personal Motorised Fleet | 4.89% |
| Commercial Shared Fleet | 13.81% |
| Government Transit Fleet | 3.81% |
| Special-purpose Fleet | 4.67% |

### Forecast Growth (2025–2050)

| Category | Annual Growth |
|----------|---------------|
| Freight Fleet | 3.57% |
| Personal Motorised Fleet | 3.07% |
| Commercial Shared Fleet | 8.97% |
| Government Transit Fleet | 3.31% |
| Special-purpose Fleet | 4.94% |

## Repository Structure

```text
project/
│
├── data/
├── scripts/
├── outputs/
├── maps/
├── figures/
├── Step_wise_prediction_modelling.py
├── README.md
├── requirements.txt
└── CITATION.cff
```

## Applications

- Transport Planning
- Freight Corridor Assessment
- Regional Mobility Analysis
- Vehicle Ownership Forecasting
- Infrastructure Investment Planning
- Transport Geography Research

## Citation

If you use this work, please cite the associated Journal of Transport Geography publication.
