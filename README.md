# Global Human Development Analysis (HDI)

## Project Overview

This project analyzes changes in the Human Development Index (HDI) across countries from 1990 to 2023 using data from the United Nations Development Programme (UNDP).

The main goal of this project is to explore long-term human development trends, compare progress between countries, and examine Iran's development trajectory in global and regional contexts.

This project was developed as a data analysis portfolio project using Python, with a focus on data preparation, exploratory data analysis, visualization, and statistical analysis.

---

## Research Questions

This analysis focuses on the following questions:

- How has global HDI changed between 1990 and 2023?
- Which countries achieved the largest improvements in human development?
- How has Iran's HDI changed over time?
- How does Iran compare with selected countries in the region?
- Is there a relationship between initial HDI level and future growth?

---

## Dataset

**Source:** United Nations Development Programme (UNDP)  
**Dataset:** Human Development Report 2025 - Composite Indices Time Series

The dataset contains historical Human Development Index values for countries between 1990 and 2023.

Main variables used:

- Country code (ISO3)
- Country name
- Region
- Yearly HDI values
- HDI categories

---

## Analysis Workflow

The project workflow includes:

1. Loading and inspecting the dataset
2. Cleaning and preparing the data
3. Transforming HDI time-series data
4. Analyzing global HDI trends
5. Comparing Iran with global and regional benchmarks
6. Measuring country-level HDI growth
7. Performing regression analysis

---

## Data Preparation

Several preprocessing steps were performed:

- Checking dataset structure and data types
- Identifying missing values
- Removing non-country records
- Selecting countries with complete HDI time-series data
- Reshaping the dataset from wide format to long format
- Creating growth-related indicators

The main growth metrics used:

### Absolute Growth

The difference between HDI values in 2023 and 1990:

```
HDI 2023 - HDI 1990
```

### Relative Growth

The percentage improvement compared with the initial HDI value.

---

## Iran HDI Analysis

Iran's HDI increased from:

- **1990:** 0.626
- **2023:** 0.799

This represents:

- **Absolute growth:** 0.173
- **Relative growth:** 27.64%

The analysis also examines different development periods and changes in Iran's HDI growth pattern over time.

---

## Global HDI Growth Analysis

Countries were compared based on their HDI improvement between 1990 and 2023.

The analysis indicates that many countries with lower initial HDI values experienced faster growth, while countries already at high development levels generally showed slower improvements.

---

## Regional Comparison

Iran's 2023 HDI was compared with selected countries in the region, including:

- United Arab Emirates
- Saudi Arabia
- Bahrain
- Qatar
- Türkiye
- Other neighboring countries

This comparison highlights differences in development outcomes among countries with different economic and social conditions.

---

## HDI Convergence and Regression Analysis

A regression analysis was performed to examine the relationship between:

- Initial HDI level in 1990
- HDI growth between 1990 and 2023

The purpose was to investigate whether countries starting from lower development levels tended to experience higher growth rates.

Residual analysis was also used to identify countries that performed above or below the expected trend.

---

# Visualizations

## Iran HDI Trend

![Iran HDI Trend](images/iran_hdi_trend.png)

---

## Iran Compared with Global Average

![Iran vs Global Average](images/iran_vs_global_average.png)

---

## Regional HDI Ranking

![Regional HDI Ranking](images/regional_hdi_ranking.png)

---

## HDI Convergence Regression

![HDI Convergence Regression](images/hdi_convergence_regression.png)

---

# Key Findings

The main observations from this analysis include:

- Global HDI increased significantly between 1990 and 2023.
- Iran experienced considerable improvement in HDI during this period.
- Countries with lower initial HDI levels often achieved faster growth.
- Some countries performed better than expected based on their starting development level.
- Human development progress varies significantly across regions.

---

# Skills Demonstrated

Through this project, I practiced:

- Data cleaning and preprocessing with Pandas
- Exploratory Data Analysis (EDA)
- Time-series data analysis
- Data visualization
- Statistical comparison
- Linear regression analysis
- Communicating analytical results

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook

---

# Project Structure

```
global-development-data-analysis/

├── 01_data_profiling.ipynb
├── README.md
├── requirements.txt

├── data/
│   └── raw/
│       └── HDR25_Composite_indices_complete_time_series.csv

└── images/
    ├── iran_hdi_trend.png
    ├── iran_vs_global_average.png
    ├── regional_hdi_ranking.png
    └── hdi_convergence_regression.png
```

---

# Limitations

This project focuses on identifying trends and statistical relationships in HDI data.

Regression analysis can reveal patterns and associations, but it cannot prove direct causal relationships.

A deeper analysis would require additional factors such as:

- Economic indicators
- Education systems
- Healthcare access
- Inequality measures
- Social and political factors

---

# Conclusion

This project provided practical experience in working with real-world development data.

By combining data cleaning, visualization, statistical analysis, and regression modeling, this analysis explores how human development has changed over time and how countries differ in their development trajectories.

The project demonstrates a complete data analysis workflow, from raw data preparation to generating insights and communicating results.