# Global YouTube Statistics (2023) — Exploratory Data Analysis & Feature Engineering

## Project Overview
This repository contains an end-to-end **Exploratory Data Analysis (EDA)**, **Data Cleaning**, and **Feature Engineering** project based on the **Global YouTube Statistics 2023** dataset (995 top YouTube channels across 28 features). The goal is to explore channel performance patterns, handle missing and invalid records, and engineer meaningful features to understand what drives subscriber growth and yearly earnings.

## Project Structure
* **`Global_Youtube_Statisctics_2023.ipynb`** — Complete Jupyter Notebook containing all analysis stages, visualizations, data cleaning steps, and feature engineering transformations.
* **`Global YouTube Statistics.csv`** — Original raw dataset from Kaggle.

## Workflow & Methodology

### Part I: Exploratory Data Analysis (EDA)
1. **First Look at the Data:** Inspected sample records, data types (21 numeric, 7 categorical), and summary statistics.
2. **Data Quality Inspection:** Checked for duplicate records (`0` found), visualized missing value percentages, and investigated missingness patterns using cross-tabulations.
3. **Univariate Analysis:** Analyzed target skewness (`highest_yearly_earnings`), applied log transformations (`np.log1p`), inspected real-world outliers via boxplots, and visualized top categories, countries, and channel creation trends (2005–2022).
4. **Bivariate & Multivariate Analysis:** Built correlation heatmaps, compared median yearly earnings across top categories, and analyzed subscriber-to-view relationships across content genres.

### Part II: Data Preparation & Feature Engineering
5. **Data Cleaning:** Removed redundant columns (`rank`, `Abbreviation`, `Title`), imputed missing categorical values with `"Unknown"`, filled inactive 30-day metrics with `0`, imputed country demographics with the median, and removed 5 missing dates plus 1 invalid `1970` record (retaining **989 clean rows** and **0 missing values**).
6. **Feature Engineering:** Created domain-specific features (`views_per_video`, `recent_view_share`, `channel_age`, `subs_vs_category`, `size_tier`, `name_length`, `is_brand_name`), compared `StandardScaler` vs. `RobustScaler`, applied `Ordinal`, `Frequency`, and `One-Hot` encoding, and dropped multicollinear earnings columns.

## Key Insights
* **Recent Engagement Matters Most:** `video_views_for_the_last_30_days` shows the strongest positive correlation with yearly earnings (**0.68**), whereas total upload count has a very weak correlation (**0.17**).
* **Skewed Earnings Distribution:** Yearly earnings are heavily right-skewed (`median = 2.60M USD` vs. `mean = 7.08M USD`), driven by mega-channels such as *T-Series*, *Cocomelon*, and *MrBeast*.
* **Category & Geographic Leaders:** `Entertainment` and `Music` lead in total channel count, while **News & Politics** and **Music** achieve the highest median yearly earnings. Globally, the **United States** and **India** dominate the platform.

## Tools & Libraries
* **Python 3**
* **Data Manipulation:** `pandas`, `numpy`
* **Visualization:** `matplotlib`, `seaborn`
* **Preprocessing & Encoding:** `scikit-learn` (`StandardScaler`, `RobustScaler`, `OrdinalEncoder`, `OneHotEncoder`)
