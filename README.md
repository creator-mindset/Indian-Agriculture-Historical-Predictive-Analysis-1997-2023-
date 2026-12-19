# 🌾 Indian Agriculture: Historical & Predictive Analysis (1997–2023)

## 📌 Project Overview

This project focuses on studying Indian Agriculture data to uncover production patterns, evaluate yield performance and explore how to estimate production with Machine Learning.

The project follows a data analytics workflow, beginning with data preparation and transformation using Microsoft Power Query. Next comes Exploratory Data Analysis and Machine Learning with Python. Finally, it ends with data visualization and dashboard creation using Tableau.

The goal is to turn Indian Agriculture data into useful insights that help us understand state‑wise and district‑wise performance across India.

## 🎯 Project Objectives

- Analyze past production across states and districts.

- Examine how cultivated area relates to production.

- Check yield consistency using calculated yield validation.

- Identify which states and districts perform well and which do not.

- Use Random Forest Regression to estimate production.

- Create Tableau dashboards for exploring data and making decisions.

## 🛠️ Tools & Technologies

| Tool | Purpose |

|---|---|

| Microsoft Excel | Initial data handling |

| Power Query | Data cleaning and transformation |

Python | Data analysis and predictive modeling |

| Pandas | Data manipulation and analysis |

| Scikit-learn | Random Forest Regression |

| Tableau Desktop | Interactive dashboards and visualizations |

| Google Colab | Python development environment |

## 🔄 Project Workflow

### 1. Data Preparation & Transformation – Power Query

Power Query was used to prepare and transform the Indian Agriculture dataset before analysis.

Key activities included:

- Structuring records.

- Preparing State, District and Financial Year fields.

- Working with cultivated area and production variables.

- Calculating yield.

- Comparing reported yield with calculated yield.

- Creating a yield validation status to assess data quality.

The transformed dataset contains 16,234 records and 8 analytical fields.

### 2. Exploratory Data Analysis – Python

Python and Pandas were used to explore production patterns and validate the transformed dataset.

Analysis included:

- Identifying states with average production.

- Examining yield validation results.

- Comparing actual and predicted state‑level estimates.

**Yield Validation Results:**

- Match: 99.40%

- Review: 0.57%

- Not Checkable: 0.04%

### 3. Analysis – Random Forest Regression

A Random Forest Regressor from Scikit-learn was used to estimate production.

**Model Configuration:**

- Algorithm: Random Forest Regression

- Number of Estimators: 100

- Target Variable: Production_Tonnes

- Input Features: State and Area_Hectares

- Categorical Encoding: One‑Hot Encoding

- Train‑Test Split: 80:20

- Random State: 42

The model was trained using state‑level data and cultivated area to estimate production.

Predicted production values were then summed by state to find states with predicted production.

### 4. Interactive Dashboard Development – Tableau

Two interactive Tableau dashboards were created to show the findings.

#### Dashboard 1: Indian Agriculture – Executive Overview

The Executive Overview dashboard shows five KPIs:

1. Production

2. Cumulative Cultivated Area

3. Average Yield

4. States & UTs Covered

5. Districts Covered

**Visualizations:**

- Yearly Production Trend

- 10 States by Production

- Top 10 Districts by Production

- State Map of Production

- Cultivated Area vs Production Scatter Plot

**Interactive Features:**

- Financial Year filter

- State‑wise geographic analysis

- Interactive map tooltips

- Production share analysis

- Dashboard navigation

#### Dashboard 2: District‑Level Agriculture Analysis

This dashboard focuses on district performance.

**Visualizations:**

- 10 Districts by Production

- District Scatter Plot of Area vs Production

**Interactive Features:**

- State selection filter

- Financial Year filter

- Context filters for dynamic ranking

- Dashboard filter actions

- Interactive chart selection

- Navigation between dashboards

## 📊 Key Analytical Areas

- Historical production patterns.

- State and district production comparison.

- Cultivated area and production relationships are examined.

- Agricultural yield validation is performed.

- Machine Learning-based production estimation is carried out.

- Interactive geographical analysis is conducted.

## 📁 Dataset Information

The transformed dataset contains the following fields:

| Column Description |

|---|---|

| State | Indian state or union territory |

| District | District name |

| Financial_Year | financial year |

| Area_Hectares | Cultivated area |

Production_Tonnes | Agricultural production |

| Yield_Tonnes_Per_Hectare Reported yield |

| Calculated_Yield | Calculated yield |

| Yield_Check Yield validation status |

## 🚀 Project Outcomes

- Prepared and transformed a 16,234-record agricultural dataset.

- Performed exploratory analysis of state-wise agricultural performance.

- Implemented a Random Forest Regression model for production estimation.

- Developed two interactive Tableau dashboards.

- Created district-level comparisons.

- Integrated data preparation, analytical modeling and business intelligence into one workflow.

## 💡

I find this project demonstrates an end-to-end approach to data analytics by combining data transformation, exploratory analysis, Machine Learning and interactive business intelligence.

It highlights how data analytics tools can be used together to understand agricultural performance, examine production patterns and generate model-based production estimates.

The project also demonstrates skills in data preparation, statistical exploration, predictive modeling, dashboard development and analytical storytelling.

---

**Developed as an end-to-end Data Analytics & Machine Learning project.**
