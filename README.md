# R Time Series Analysis Tutorial

This repository contains practical examples and tutorials for time series analysis using R, including hands-on exercises with real-world datasets.

## Repository Structure

```
R_timeseries_tutorial/
├── task 1/          # Main tutorial notebook with comprehensive time series analysis
├── task 2/          # Bitcoin price analysis assignment
└── task 3/          # Multiple datasets for time series practice
```

## Task 1: Comprehensive Time Series Analysis Tutorial

**File:** `timeseries_R.ipynb` (Jupyter Notebook with R kernel)

This interactive notebook provides a complete walkthrough of time series analysis techniques:

### Topics Covered

1. **Data Loading and Preprocessing**
   - Reading CSV data
   - Column renaming and data cleaning
   - Creating lagged variables

2. **Exploratory Data Analysis**
   - Scatter plots for consecutive day analysis
   - Correlation analysis between consecutive observations
   - Time series visualization with ggplot2

3. **Time Series Components**
   - Moving averages (2-point, 8-point, 10-point)
   - Mean value calculation and visualization
   - Trend identification

4. **Stationarity Testing**
   - Augmented Dickey-Fuller (ADF) test
   - Differencing techniques
   - Mean and variance analysis of differences

5. **Seasonal Decomposition**
   - STL decomposition (Seasonal and Trend decomposition using Loess)
   - Trend, seasonal, and remainder component extraction
   - ACF analysis of seasonal components
   - Spectral analysis for cyclical patterns

6. **White Noise and Cosine Noise Analysis**
   - Ljung-Box test for autocorrelation
   - Shapiro-Wilk normality test
   - Cosine model fitting with various frequencies
   - Periodogram analysis

7. **Feature Engineering**
   - Lagged feature creation (custom function)
   - Multi-lag feature generation

8. **Model Development and Comparison**
   - Linear trend models
   - Quadratic trend models
   - Seasonal models
   - Cosine/sine trend models
   - Combined models (linear + seasonal, linear + cosine)
   - Model comparison using AIC, BIC, and R²

9. **Residual Analysis**
   - Standardized residuals
   - QQ plots for normality
   - ACF plots
   - Durbin-Watson test
   - Box-Pierce test
   - Runs test for independence

10. **Forecasting**
    - Cosine model forecasting
    - Prediction intervals
    - Multi-step ahead forecasting

### Required R Libraries

```r
library(ggplot2)      # Data visualization
library(dplyr)        # Data manipulation
library(zoo)          # Moving averages
library(tseries)      # Time series tests (ADF)
library(forecast)     # STL decomposition and forecasting
library(nortest)      # Normality tests
library(lmtest)       # White noise tests
library(gridExtra)    # Multiple plot arrangement
```

## Task 2: Bitcoin Price Analysis

**Data:** `assignment2Data2025.csv`

Contains monthly Bitcoin price data from August 2011 to January 2025.

- **Format:** Date (MM/YYYY), Bitcoin Price
- **Records:** 163 months of historical data
- **Use Case:** Long-term trend analysis, seasonal patterns, price forecasting

**Additional Resources:**
- `links.txt`: References to RMIT report writing guidelines

## Task 3: Practice Datasets

This folder contains multiple real-world datasets for practicing time series analysis:

### 1. COVID-19 Data
- **File:** `Covid 19 Confirmed Cases-Kerala.csv`
- **Description:** Confirmed COVID-19 cases in Kerala, India (Jan 31, 2020 - May 22, 2022)
- **Source:** [Kaggle](https://www.kaggle.com/datasets/anandhuh/covid19-confirmed-cases-kerala)

### 2. Airline Passengers
- **File:** `airline-passengers.csv`
- **Description:** Monthly airline passenger data starting from 1949
- **Use Case:** Classic time series dataset for seasonal decomposition

### 3. Pharmaceutical Sales
- **File:** `salesdaily.csv`
- **Description:** Sales volume data for various pharmaceutical products including:
  - Anti-inflammatory and antirheumatic products
  - Analgesics and antipyretics
  - Psycholeptic drugs
  - Antihistamines
- **Source:** [Kaggle](https://www.kaggle.com/code/milanzdravkovic/pharma-sales-data-analysis-and-forecasting/notebook)

### 4. Vehicle Data
- **File:** `Vehicle.csv`
- **Description:** Hourly vehicle counts on a highway (August 1995, ~70 days)
- **Source:** [Kaggle](https://www.kaggle.com/datasets/ddosad/vehicle-accidents)

### 5. Power Consumption
- **File:** `powerconsumption.csv`
- **Description:** Time series data for power consumption analysis

## Getting Started

### Prerequisites

1. Install R (version ≥ 4.0 recommended)
2. Install Jupyter Notebook with R kernel (IRkernel)
3. Install required R packages:

```r
install.packages(c("ggplot2", "dplyr", "zoo", "tseries",
                   "forecast", "nortest", "lmtest", "gridExtra"))
```

### Running the Tutorial

1. Clone this repository
2. Open `task 1/timeseries_R.ipynb` in Jupyter Notebook
3. Run cells sequentially to follow along with the analysis
4. Experiment with the datasets in `task 3/` using similar techniques

## Key Learning Outcomes

After completing this tutorial, you will be able to:

- ✓ Load and preprocess time series data in R
- ✓ Visualize time series with trend lines and moving averages
- ✓ Test for stationarity using statistical tests
- ✓ Decompose time series into trend, seasonal, and random components
- ✓ Build and compare multiple forecasting models
- ✓ Perform comprehensive residual diagnostics
- ✓ Generate forecasts with confidence intervals
- ✓ Apply time series techniques to real-world datasets

## Model Comparison Framework

The tutorial demonstrates a systematic approach to model comparison:

| Criterion | Description |
|-----------|-------------|
| **AIC** | Akaike Information Criterion (lower is better) |
| **BIC** | Bayesian Information Criterion (lower is better) |
| **R²** | Proportion of variance explained (higher is better) |
| **Adjusted R²** | R² adjusted for number of predictors |

## Additional Notes

- The notebooks use Google Colab paths (`/content/`), adjust these paths for local execution
- Visualizations are generated using ggplot2 for publication-quality graphics
- Model diagnostics include multiple statistical tests to ensure validity

## References

- [RMIT Learning Lab - Report Structures](https://learninglab.rmit.edu.au/assessments/reports/sample-report-structures/)
- Various Kaggle datasets (links provided in individual data description files)

## License

This is an educational repository for learning time series analysis with R.

## Contributing

This repository is part of a tutorial series. Feel free to use the code and datasets for learning purposes.
