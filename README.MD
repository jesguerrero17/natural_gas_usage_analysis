# U.S. Natural Gas Consumption Analytics Dashboard

## Executive Summary:

This project analyzes ten years of U.S. natural gas consumption data (2014–2024) to uncover structural trends in demand, sector‑level usage patterns, and long‑term growth dynamics. Using modern data engineering and analytics workflows, the analysis highlights how natural gas supports grid reliability, economic activity, and energy planning in the United States. The findings identify which sectors are driving growth, which remain stable, and where volatility or seasonality may signal operational or policy risks. These insights support decision‑making for utilities, energy suppliers, regulators, and infrastructure planners.

## Business Case:

The average American uses roughly 30 kWh of energy per day, spanning heating, cooling, appliances, and electronics. Despite this high demand, U.S. electricity customers experienced only about 11 hours of outages in 2024, reflecting a system reliability rate of 99.87%. Such reliability depends on careful planning, diversified sourcing, and real‑time monitoring of energy inputs, one of the most critical being natural gas.

Natural gas fuels electricity generation, industrial processes, residential heating, and commercial operations. Understanding its historical consumption patterns is essential for:

- Forecasting future demand
- Planning infrastructure investments
- Managing supply chain and storage
- Evaluating policy impacts
- Supporting grid reliability and resilience

This analysis provides a decade‑long view of natural gas consumption across major U.S. sectors, enabling stakeholders to make data‑driven decisions grounded in historical performance and emerging trends.

## Methodology:

The analysis follows a structured, reproducible data workflow: Data Acquisition, Data Cleaning & Preparation, Analysis Techniques, Validation.

### Data Acquisition

- Collected monthly U.S. natural gas consumption data from public datasets.
- Extracted sector‑level categories such as:
- Residential
- Commercial
- Industrial
- Electric Power
- Pipeline Fuel
- Lease & Plant Fuel
- Vehicle Fuel
- Delivered to Consumers

### Data Cleaning & Preparation

- Standardized column names and data types.
- Removed nulls, duplicates, and inconsistent sector labels.
- Converted monthly data into:
- Yearly aggregates
- Indexed growth series (base year = 100)
- Sector‑level time series

### Analysis Techniques

- Indexed growth analysis to compare sectors with different absolute scales.
- Year‑over‑year growth calculations.
- Sector mix analysis to understand shifting contributions.
- Visualization using:
- Line charts for indexed growth
- Stacked bar charts for yearly totals
- Sector comparison tables

### Validation

- Cross‑checked totals against published summaries.
- Ensured reproducibility through modular Python scripts.

### Skills & Tools Used

- Python (pandas, numpy, matplotlib, seaborn)
- Data Engineering (cleaning, transformation, validation)
- Time Series Analysis (growth indexing, rolling metrics)
- Energy Analytics (sector‑level consumption modeling)
- Visualization (stacked bar charts, line charts, comparative dashboards)
- Documentation & Reporting (README, methodology notes)

## Results & Business Recommendations:

### Key Findings

- Natural Gas Consumptions follows clear seasonal trends in reaction to heating and cooling needs.
  ![alt text](image-2.png)
- Total Natural Gas Usage up .... percent since 2014, holding true Year over Year.
- Average Consumption up Year over Year despite seasonal fluctuations.
  ![alt text](image-3.png)
- Electric Power Consumption shows the strongest long‑term growth, with indexed values exceeding 200+, indicating more than a doubling over the decade.
  ![alt text](image.png)
- Industrial Consumption remains consistently high and stable, reflecting its role as a backbone of U.S. manufacturing.
- Residential and Commercial Consumption show strong seasonality but limited long‑term growth.
- Vehicle Fuel Consumption shows the highest volatility, reflecting niche adoption and sensitivity to market conditions.
- Delivered to Consumers and Pipeline Fuel show moderate, steady growth aligned with infrastructure expansion.
  ![alt text](image-1.png)

### Business Recommendations

- Prioritize investment in natural‑gas‑fired electric generation, as it remains the fastest‑growing and most stable demand driver.
- Strengthen pipeline and storage infrastructure to support industrial and electric power sectors, which show sustained high consumption.
- Monitor policy and market shifts affecting vehicle fuel consumption due to its volatility.
- Develop targeted efficiency programs for residential and commercial sectors, where seasonality drives predictable peaks.
- Use indexed growth metrics in planning models to compare sectors on a normalized basis and identify emerging demand hotspots.

## Next Steps

With additional time or resources, the following enhancements would deepen the analysis:

- Forecasting Models: Build forecasting models to project 2025–2030 demand.
- Price Elasticity Analysis: Compare natural gas prices with consumption to quantify sensitivity.
- Cross‑Energy Comparison: Evaluate natural gas trends relative to petroleum, and renewables.
- Regional Analysis: Break down consumption by census region or state to identify geographic drivers.
