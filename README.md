# 🌾 Indian Agriculture: Historical & Predictive Analysis (1997–2023)

## 📌 Project Overview

This project focuses on analyzing Indian agricultural data to uncover historical production patterns, evaluate agricultural yield performance, and explore production estimation using Machine Learning.

The project follows an end-to-end data analytics workflow, starting with data preparation and transformation using **Microsoft Power Query**, followed by Exploratory Data Analysis (EDA) and Machine Learning using **Python**, and concluding with interactive data visualization and dashboard development using **Tableau**.

The objective is to transform raw agricultural data into meaningful insights that help understand state-wise and district-wise agricultural performance across India.

## 🎯 Project Objectives

- Analyze historical agricultural production across Indian states and districts.
- Examine the relationship between cultivated area and agricultural production.
- Evaluate yield consistency using calculated yield validation.
- Identify high-performing and low-performing states and districts.
- Apply Random Forest Regression to estimate agricultural production.
- Develop interactive Tableau dashboards for data exploration and decision-making.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Initial data handling |
| Power Query | Data cleaning and transformation |
| Python | Data analysis and predictive modeling |
| Pandas | Data manipulation and analysis |
| Scikit-learn | Random Forest Regression |
| Tableau Desktop | Interactive dashboards and visualizations |
| Google Colab | Python development environment |

## 🔄 Project Workflow

### 1. Data Preparation & Transformation – Power Query

Power Query was used to prepare and transform the agricultural dataset before performing analysis.

Key activities included:
- Structuring agricultural records.
- Preparing State, District and Financial Year fields.
- Working with cultivated area and production variables.
- Calculating agricultural yield.
- Comparing reported yield with calculated yield.
- Creating a yield validation status for data quality assessment.

The transformed dataset contains **16,234 records and 8 analytical fields**.

### 2. Exploratory Data Analysis – Python

Python and Pandas were used to explore agricultural production patterns and validate the transformed dataset.

Analysis included:
- Identifying states with comparatively lower average agricultural production.
- Examining yield validation results.
- Comparing actual and predicted state-level production estimates.

**Yield Validation Results:**
- Match: 99.40%
- Review: 0.57%
- Not Checkable: 0.04%

### 3. Predictive Analysis – Random Forest Regression

A Random Forest Regressor from Scikit-learn was implemented to estimate agricultural production.

**Model Configuration:**
- Algorithm: Random Forest Regression
- Number of Estimators: 100
- Target Variable: Production_Tonnes
- Input Features: State and Area_Hectares
- Categorical Encoding: One-Hot Encoding
- Train-Test Split: 80:20
- Random State: 42

The model was trained using state-level categorical information and cultivated area to estimate agricultural production.

The predicted production values were subsequently aggregated by state to examine states with comparatively lower predicted production.

### 4. Interactive Dashboard Development – Tableau

Two interactive Tableau dashboards were developed to communicate the analytical findings.

#### Dashboard 1: Indian Agriculture – Executive Overview

The Executive Overview dashboard includes five major KPIs:

1. Total Agricultural Production
2. Cumulative Annual Cultivated Area
3. Average Agricultural Yield
4. States & UTs Covered
5. Districts Covered

**Visualizations:**
- Year-wise Agricultural Production Trend
- Top 10 States by Agricultural Production
- Top 10 Districts by Agricultural Production
- State-wise Agricultural Production Map
- Cultivated Area vs Agricultural Production Scatter Plot

**Interactive Features:**
- Financial Year filter
- State-wise geographical analysis
- Interactive map tooltips
- Production share analysis
- Dashboard navigation

#### Dashboard 2: District-Level Agriculture Analysis

This dashboard focuses on district-level agricultural performance.

**Visualizations:**
- Top 10 Districts by Agricultural Production
- District-wise Cultivated Area vs Production Scatter Plot

**Interactive Features:**
- State selection filter
- Financial Year selection filter
- Context filters for dynamic district ranking
- Dashboard filter actions
- Interactive chart selection
- Navigation between dashboards

## 📊 Key Analytical Areas

- Historical agricultural production patterns.
- State-wise and district-wise production comparison.
- Cultivated area and production relationships.
- Agricultural yield validation.
- Machine Learning-based production estimation.
- Interactive geographical analysis.

## 📁 Dataset Information

The transformed dataset contains the following fields:

| Column | Description |
|---|---|
| State | Indian state or union territory |
| District | District name |
| Financial_Year | Agricultural financial year |
| Area_Hectares | Cultivated area |
| Production_Tonnes | Agricultural production |
| Yield_Tonnes_Per_Hectare | Reported yield |
| Calculated_Yield | Calculated yield |
| Yield_Check | Yield validation status |

## 🚀 Project Outcomes

- Prepared and transformed a 16,234-record agricultural dataset.
- Performed exploratory analysis of state-wise agricultural performance.
- Implemented a Random Forest Regression model for production estimation.
- Developed two interactive Tableau dashboards.
- Created geographical and district-level comparisons.
- Integrated data preparation, analytical modeling and business intelligence into one workflow.

## 💡 Conclusion

This project demonstrates an end-to-end approach to agricultural data analytics by combining data transformation, exploratory analysis, Machine Learning and interactive business intelligence.

It highlights how data analytics tools can be used together to understand historical agricultural performance, examine production patterns and generate model-based production estimates.

The project also demonstrates practical skills in data preparation, statistical exploration, predictive modeling, dashboard development and analytical storytelling.

---

**Developed as an end-to-end Data Analytics & Machine Learning project.**
