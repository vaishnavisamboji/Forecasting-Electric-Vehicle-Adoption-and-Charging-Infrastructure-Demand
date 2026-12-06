
# Forecasting EV Adoption and Charging Infrastructure Demand

## Project Overview

The rapid adoption of Electric Vehicles (EVs) is increasing the demand for accessible and reliable charging infrastructure. However, charging infrastructure needs to grow at the same pace as EV adoption to avoid shortages and improve accessibility.

This project analyzes electric vehicle adoption trends across Washington State, forecasts future EV growth at the county level, and compares projected EV demand with existing charging infrastructure.

Using historical EV transaction data, time-series forecasting, and charging station data, the project identifies counties that may require additional charging infrastructure and provides recommendations for potential investment locations.

## Project Highlights

- Analyzed **948,994 electric vehicle records** from Washington State.
- Studied EV adoption trends across **39 counties**.
- Identified the **10 counties with the highest EV purchase activity** for detailed forecasting.
- Developed individual time-series forecasting models using **Auto-ARIMA and SARIMAX**.
- Used a chronological **75:25 train-test split** to evaluate forecasting models.
- Analyzed **2,762 charging station records** from the NREL Alternative Fuel Stations API snapshot.
- Compared projected EV counts against existing charger counts to calculate the **EVs-per-charger ratio**.
- Identified Clark, Snohomish, and Kitsap as counties with particularly high projected EV-to-charger ratios.
- Provided infrastructure investment recommendations based on EV adoption, charger availability, and geographic factors.

## Business Problem

As EV adoption increases, charging infrastructure must expand to support the growing number of electric vehicles.

The key questions addressed in this project were:

1. How has EV adoption changed across Washington State over time?
2. Which counties have the highest EV adoption?
3. Which electric vehicle models are most popular in different counties?
4. How many EVs are expected in each county in the future?
5. Does the existing charging infrastructure appear sufficient to support projected EV growth?
6. Which counties should be prioritized for additional charging infrastructure?

## Dataset and Data Sources

### 1. Washington State Electric Vehicle Dataset

Source: [Washington State Open Data Portal](https://data.wa.gov/)

- Dataset: Electric Vehicle Population / Transaction Records (`rpr4-cgyd`)
- Records collected: 948,994
- Original columns: 34
- Geographic coverage: Washington State

Important features included:

| Feature | Description |
|---|---|
| `electric_vehicle_type` | Battery EV or Plug-in Hybrid EV |
| `make` | Vehicle manufacturer |
| `model` | Vehicle model |
| `model_year` | Vehicle manufacturing year |
| `electric_range` | Estimated electric driving range |
| `transaction_date` | Date of vehicle transaction |
| `transaction_type` | Original Title, Transfer Title, registration, etc. |
| `county` | County of vehicle registration |
| `city` | City of vehicle registration |
| `zip` | ZIP code |

### 2. EV Charging Station Dataset

Source: [NREL Alternative Fuel Stations API](https://developer.nrel.gov/docs/transportation/alt-fuel-stations-v1/)

Charging station information was collected for Washington State, including location and station details.

The October 2024 snapshot contained 2,762 records across different station status codes.

### 3. ZIP Code to County Mapping

A ZIP-to-county reference dataset was used to map charging station ZIP codes to Washington counties. This allowed charging station counts to be compared with EV adoption data at the county level.

## Project Workflow

### 1. Data Collection

Collected EV transaction records using the Socrata API.

The data was downloaded in batches of 50,000 records to handle the large dataset.

Charging station information was collected separately using the NREL Alternative Fuel Stations API.

### 2. Data Cleaning and Preprocessing

Used Pandas to prepare the datasets for analysis.

Key steps included:

- Converted transaction dates into datetime format.
- Created a month-year feature for time-based analysis.
- Removed government-related fields that were not relevant to the business objective.
- Filtered transaction types to focus on Original Title and Transfer Title records.
- Removed duplicate transactions using vehicle ID and transaction month.
- Removed records without county information.
- Filtered records to Washington State.
- Handled missing city and ZIP code values.
- Standardized vehicle model names.
- Prepared monthly time-series data for each county.

### 3. Exploratory Data Analysis (EDA)

Explored EV adoption patterns across Washington State.

The analysis included:

- Distribution of Battery Electric Vehicles (BEVs) and Plug-in Hybrid Electric Vehicles (PHEVs).
- Overall EV adoption trends over time.
- County-level EV adoption comparisons.
- Identification of the top 10 counties by EV purchase activity.
- Analysis of the most popular EV manufacturers and models in each county.

King County had the highest number of original-title transactions, followed by Snohomish, Pierce, and Clark counties.

Tesla Model 3 and Model Y were among the popular models identified in the county-level analysis.

### 4. Time-Series Forecasting

Developed separate forecasting models for the following 10 counties:

1. King
2. Snohomish
3. Pierce
4. Clark
5. Kitsap
6. Thurston
7. Spokane
8. Whatcom
9. Benton
10. Skagit

**Forecasting methodology:**

**Step 1 – Monthly aggregation**

Aggregated original-title transactions by month and county. Calculated cumulative monthly counts to represent the historical EV adoption trend.

**Step 2 – Seasonality analysis**

Used seasonal decomposition from Statsmodels to examine the trend, seasonal component, and residual patterns in each county's time series.

**Step 3 – Train-test split**

Split the time-series data chronologically:

- 75% training data
- 25% testing data

The training period covered February 2010 to January 2021, while the testing period covered February 2021 to September 2024.

**Step 4 – Model selection**

Used Auto-ARIMA from the Pmdarima library to search for suitable ARIMA and seasonal parameters.

A seasonal period of 12 was considered to account for annual patterns in monthly data.

Model selection considered the Akaike Information Criterion (AIC).

**Step 5 – SARIMAX model development**

Implemented SARIMAX models using Statsmodels with the selected parameters.

Different counties used different model configurations based on their historical time-series patterns.

**Step 6 – Model evaluation**

Compared forecasts against actual test data and examined model diagnostics, including:

- Residual plots
- Residual distribution
- Normal Q-Q plots
- Residual autocorrelation (ACF)
- Ljung-Box test

**Step 7 – Future forecasting**

After evaluating the models, refitted the selected models using the complete historical dataset and generated future EV predictions.

The forecasts included lower and upper prediction bounds to represent uncertainty.

### 5. Charging Infrastructure Analysis

Analyzed existing EV charging stations across Washington State.

The workflow included:

- Collected charging station records from NREL.
- Filtered station information for Washington State.
- Mapped ZIP codes to county names.
- Counted charging stations in each county.
- Visualized charger distribution using bar charts and Folium maps.

This analysis helped understand how existing charging infrastructure was distributed geographically.

### 6. EV-to-Charger Ratio Analysis

Combined county-level EV forecasts with existing charging station counts.

The main metric was:

**EVs per Charger**

```python
EVs per Charger = Predicted EV Count / Existing Charger Count
```

This metric provided a simple way to compare projected EV demand with the existing number of charging stations.

A higher ratio indicates that more EVs would be sharing each existing charger, suggesting a possible infrastructure gap.

The analysis also compared historical EV counts with projected EV counts to estimate additional EV adoption.

## Key Findings and Business Insights

### 1. EV Adoption Is Increasing

Washington State experienced substantial growth in EV adoption over the analyzed period.

The cumulative monthly transaction analysis showed an increasing trend across major counties.

### 2. Adoption Is Concentrated in Certain Counties

King County recorded the highest original-title transaction activity.

Snohomish, Pierce, Clark, and other major counties also showed significant EV adoption.

### 3. Popular EV Models

Tesla Model 3 and Model Y were among the frequently purchased models identified across counties.

Understanding vehicle preferences can help charging infrastructure providers consider connector compatibility and charging requirements.

### 4. Counties with High Projected EV-to-Charger Ratios

The analysis highlighted the following counties:

| County | Projected EVs per Charger |
|---|---:|
| Clark | 260 |
| Snohomish | 233 |
| Kitsap | 160 |

These ratios were based on the project's November 2026 forecast comparison and October 2024 charging station snapshot.

The results suggest that these counties may need additional charging infrastructure as EV adoption grows.

## Infrastructure Investment Recommendations

Based on the EV adoption forecasts, charger distribution, and geographic considerations, the project identified four counties for potential infrastructure investment.

**1. Clark County**

- High projected EV-to-charger ratio.
- Close to Portland, Oregon, and Portland International Airport.
- Opportunities near commercial centers and major travel routes.

**2. Snohomish County**

- High projected EV demand.
- Proximity to Paine Field Airport.
- Opportunities near Everett, commercial areas, and Highway 2.

**3. Kitsap County**

- High projected EV-to-charger ratio.
- Ferry connections to Seattle.
- Opportunities near ferry terminals and commercial centers.

**4. Thurston County**

- Growing EV adoption.
- Home to Olympia, Washington's state capital.
- Strategic location along Interstate 5.

These recommendations provide a starting point for infrastructure planning. More detailed location-level analysis would be required before selecting actual charging station sites.

## Technologies and Libraries

| Category | Tools |
|---|---|
| Programming | Python |
| Data Collection | Socrata API, NREL API |
| Data Processing | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Time-Series Analysis | Statsmodels |
| Forecasting | Pmdarima, ARIMA, SARIMAX |
| Geospatial Visualization | Folium |
| Data Storage | CSV |

## Project Structure

```text
Forecasting-Electric-Vehicle-Adoption-and-Charging-Infrastructure-Demand/
│
├── Ev_charger-6.ipynb
├── Forecasting EV Adoption and Charging Infrastructure Demand.pptx
├── ML_final.pdf
└── README.md
```

## How to Run the Project

**1. Clone the repository**

```bash
git clone https://github.com/vaishnavisamboji/Forecasting-Electric-Vehicle-Adoption-and-Charging-Infrastructure-Demand.git
```

**2. Navigate to the project directory**

```bash
cd Forecasting-Electric-Vehicle-Adoption-and-Charging-Infrastructure-Demand
```

**3. Install the required libraries**

```bash
pip install pandas numpy matplotlib seaborn
pip install sodapy statsmodels pmdarima
pip install folium requests
```

**4. Prepare the input datasets**

The notebook requires the EV transaction dataset, the charging station snapshot, and the ZIP-to-county reference CSV.

The public datasets can be collected from their respective sources. Place the required CSV files in the working directory or update the file paths in the notebook.

**5. Configure API access**

Set up your NREL API key through an environment variable before running the charging station collection section.

**6. Run the notebook**

Open `Ev_charger-6.ipynb` in Jupyter Notebook or JupyterLab and execute the cells in order.

## Limitations and Future Improvements

- The analysis is limited to Washington State.
- The EV adoption measure uses cumulative Original Title transactions as a proxy, rather than a complete verified count of active vehicles on the road.
- The charger dataset represents an October 2024 snapshot and may not reflect current infrastructure.
- EVs-per-charger is a county-level indicator and does not account for charger speed, availability, utilization, or capacity.
- ZIP-to-county mapping may introduce geographic matching limitations.
- SARIMAX forecasts rely on historical trends and may not fully capture future policy changes, technology improvements, or sudden changes in EV adoption.
- The project could be improved by incorporating population, traffic, income, highway accessibility, and charger utilization data.
- Future work could use more granular geographic analysis to identify specific locations for new charging stations.

## Conclusion

This project combines large-scale data analysis, time-series forecasting, and geospatial analysis to address a practical infrastructure planning problem.

By analyzing nearly one million EV records, forecasting adoption across 10 major counties, and comparing projected demand with existing charging infrastructure, the project identifies areas where additional charging capacity may be needed.

The findings highlight Clark, Snohomish, Kitsap, and Thurston counties as potential investment opportunities.

The overall goal is to support data-driven decisions about where EV charging infrastructure should expand as electric vehicle adoption continues to grow.
