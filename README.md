# 🌾 Indian Agriculture: Google Trends-Based Topic Discovery, Historical & Predictive Analysis (1997–2023)
![Screenshot](Screenshot%202026-12-20%20015902.png)
## 📌 Project Overview

This project explores Indian agricultural data through an end-to-end Data Analytics and Machine Learning workflow, beginning with Google Trends-based topic discovery and progressing towards historical analysis, predictive modeling, and interactive dashboard development.

The project initially used **Google Trends** to compare public search interest across three potential topics: Crop Production, Road Accidents, and Air Quality. Based on the comparative analysis, Crop Production recorded the highest average search-interest score among the selected topics, leading to the selection of Indian Agriculture for detailed analysis.

The selected agricultural domain was then explored using historical datasets, Microsoft Power Query, Python, Random Forest Regression, and Tableau.

The primary objective is to understand historical agricultural production patterns, examine state-wise and district-wise performance, validate yield data, and estimate agricultural production using Machine Learning.

---

## 🎯 Project Objectives

- Identify a suitable analytical topic using Google Trends.
- Compare weekly search-interest patterns across multiple topics.
- Analyze historical Indian agricultural production.
- Examine the relationship between cultivated area and agricultural production.
- Validate reported agricultural yield against calculated yield.
- Apply Random Forest Regression for production estimation.
- Identify state-wise and district-wise production patterns.
- Build interactive Tableau dashboards for analytical storytelling.

---

## 🔍 Phase 1: Google Trends – Topic Discovery & Trend Analysis

Google Trends was used as the initial research tool to identify and compare potential project topics based on public search interest in India.

### Topics Compared

1. Crop Production
2. Road Accidents
3. Air Quality

### Comparative Results

| Topic | Average Search Interest |
|---|---:|
| Crop Production | 44.29 |
| Road Accidents | 42.33 |
| Air Quality | 12.25 |

### Key Findings

- Crop Production recorded the highest average Google Trends interest score among the three selected topics.
- Road Accidents recorded the second-highest average score.
- Air Quality recorded comparatively lower average search interest.
- Crop Production was selected as the primary domain for further historical and predictive analysis.

### Trend Analysis

- Analyzed weekly Google Trends search-interest data for India.
- Compared search-interest patterns across the selected topics.
- Examined variations in public search interest over time.
- Used comparative results to support the selection of the agricultural domain.

**Data Period:** 7 November 2021 – 8 November 2026

**Important:** Google Trends scores represent normalized relative search interest on a scale of 0–100, not absolute search volumes.

---

## 🛠️ Tools & Technologies

| Tool | Application |
|---|---|
| Google Trends | Topic discovery and search-interest analysis |
| Microsoft Excel | Data handling and topic comparison |
| Power Query | Data cleaning, transformation and yield validation |
| Python | Exploratory Data Analysis |
| Pandas | Data manipulation and analysis |
| Scikit-learn | Random Forest Regression |
| Tableau Desktop | Interactive dashboards |
| Google Colab | Python development environment |

---
## 🗂️ Phase 2: Data Sources & Collection

### 1. Agricultural Dataset – Government of India

**Primary Source:** Directorate of Economics & Statistics (DES), Ministry of Agriculture & Farmers Welfare, Government of India.

- **[DES – Area, Production & Yield (APY) Query Report](https://data.desagri.gov.in/website/apy-query-report-web)**
- **[Data.gov.in – District-wise, Season-wise Crop Production Statistics from 1997](https://data.gov.in/resource/district-wise-season-wise-crop-production-statistics-1997)**

The agricultural dataset contains historical, district-level information on area, production, and yield.

The data was used to examine agricultural performance across Indian states and districts over multiple financial years.

### 2. Google Trends Dataset

**Source:** Google Trends

- **[Google Trends – Explore Search Interest](https://trends.google.com/trends/)**

Google Trends data was used to compare the relative search interest of Crop Production, Road Accidents, and Air Quality in India.

The comparison helped identify Crop Production as the selected domain for the detailed agricultural analytics project.
## 🔄 Phase 3: Data Preparation & Transformation – Power Query

Power Query was used to clean, structure, and transform the historical agricultural dataset.

### Key Activities

- Data cleaning and transformation.
- Structuring State, District, and Financial Year fields.
- Preparing cultivated area and production variables.
- Calculating agricultural yield.
- Comparing calculated yield with reported yield.
- Creating a yield validation status to identify inconsistencies.

### Dataset Fields

| Field | Description |
|---|---|
| State | State or Union Territory |
| District | District name |
| Financial_Year | Agricultural financial year |
| Area_Hectares | Cultivated area |
| Production_Tonnes | Agricultural production |
| Yield_Tonnes_Per_Hectare | Reported yield |
| Calculated_Yield | Calculated agricultural yield |
| Yield_Check | Yield validation status |

---

## 📊 Phase 4: Exploratory Data Analysis – Python

Python and Pandas were used to explore agricultural production patterns and analyze yield validation results.

### Analysis Performed

- Three States with lowest productions in tonnes are Chandigarh(3977.240 Tonnes),The Dadra & Nagar Haveli and Daman and Diu(12620.833 Tonnes) and Mizoram(16507.424 Tonnes).

### Yield Validation Results

| Validation Status | Percentage |
|---|---:|
| Match | 99.40% |
| Review | 0.57% |
| Not Checkable | 0.04% |

---

## 🤖 Phase 5: Predictive Analysis – Random Forest Regression

A Random Forest Regressor from Scikit-learn was implemented to estimate agricultural production using state-level information and cultivated area.

### Model Configuration

| Parameter | Configuration |
|---|---|
| Algorithm | Random Forest Regressor |
| Target Variable | Production_Tonnes |
| Input Features | State, Area_Hectares |
| Categorical Encoding | One-Hot Encoding |
| Number of Estimators | 100 |
| Train-Test Split | 80:20 |
| Random State | 42 |

### Modeling Workflow

1. Selected State, Area_Hectares, and Production_Tonnes.
2. Removed records containing missing values.
3. Applied One-Hot Encoding to the State variable.
4. Separated independent and target variables.
5. Split the dataset into training and testing subsets.
6. Trained the Random Forest Regressor.
7. Generated predicted production estimates.
8. Aggregated predicted production by State.
9. Identified the three states with the lowest aggregated predicted production.

### Predictive Analysis Performed
- Three predicted States with lowest productions in tonnes by Random Forest Regressor are The Dadra & Nagar Haveli and Daman and Diu ( 75371.674 Tonnes),Chandigarh (95976.008 Tonnes) and Ladakh (97411.290 Tonnes).
---

## 📈 Phase 6: Interactive Tableau Dashboard Development

Two interactive dashboards were developed to present historical agricultural analysis and district-level performance.

### Dashboard 1:  Executive Overview
![Executive Overview Dashboard](Executive%20Overview.png)
**KPIs**

1. Total Agricultural Production
2. Cumulative Annual Cultivated Area
3. Average Agricultural Yield
4. States & UTs Covered
5. Districts Covered

**Visualizations**

- Annual Agricultural Production Trend.
- Top 10 States by Cumulative Production.
- State-wise Production Map.

**Interactive Features**

- Financial Year filter.
- State-wise geographical exploration.
- Dynamic map tooltips.
- Production Share Percentage.
- Interactive visualizations.
- Dashboard navigation.

### Dashboard 2: District-Level Analysis
![District-Level Analysis Dashboard](District-Level%20Analysis.png)
**Visualizations**

- Top 10 Districts by Agricultural Production.
- District-wise Cultivated Area vs Agricultural Production Scatter Plot.

**Interactive Features**

- State selection filter.
- Financial Year selection filter.
- Context filters for dynamic district ranking.
- Interactive chart filtering.
- Dashboard navigation.

---

## 💡 Key Project Outcomes

- Used Google Trends to compare three potential project domains and select Crop Production based on comparative search interest.
- Performed weekly search-interest trend analysis.
- Transformed historical agricultural data using Power Query.
- Conducted exploratory analysis using Python and Pandas.
- Applied Random Forest Regression for production estimation.
- Analyzed agricultural performance at state and district levels.
- Developed two interactive Tableau dashboards.
- Integrated topic research, data preparation, predictive modeling, and problem solving intelligence into an analytical project.

---

## 🏁 Conclusion

This project demonstrates an end-to-end approach to data analytics, starting with Google Trends-based topic discovery and progressing through historical agricultural analysis, predictive modeling, and interactive business intelligence.

By combining Google Trends, Power Query, Python, Machine Learning, and Tableau, the project demonstrates how multiple analytical tools can work together to transform raw data into structured insights and interactive visualizations.

The project highlights practical skills in trend analysis, data preparation, exploratory analysis, predictive modeling, geographical analysis, and dashboard development.

---

**Project Focus:** Google Trends | Data Analytics | Machine Learning | Agricultural Intelligence | Tableau Visualization
