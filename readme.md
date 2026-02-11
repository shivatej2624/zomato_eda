# Zomato Restaurants Exploratory Data Analysis Project.

# Project Overview:
This project explores a Zomato restaurant dataset to understand patterns in restaurant types, ratings, costs, and online services. The goal is to perform End-to-End Exploratory Data Analysis(EDA) and extract actionable insights about the Zomato restaurant ecosystem.

## Dataset 
The dataset used in this project is taken from kaggle.

Dataset link: https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants

# Dataset:
- Contents:
    - url, address, restaurant_names, online_order, table_booking,
       rate, reviews_count, phone, location, rest_type, dish_liked,
       cuisines, approx_cost(for two people), reviews_list, menu_item,
       listed_in(type), listed_in(city).

- Size: 51717 rows, 17 columns

## Project Structure

ZOMATO_EDA/
│
├── Data_loading.ipynb                  
│
├── Data_cleaning.ipynb            
│
├── Eda_analysis.ipynb
│                  
└── readme.md          

# Objective 
1. Understanding the structure and quality of the dataset.
2. Clean and preprocess data(handle missing values, fix datatypes, remove inconsistencies).
3. Perform Univariate, Bivariate, and Multivariate Analysis to answer business questions.

# Analysis Steps
1. Data Cleaning

    - Renamed columns for readability.

    - Converted Rate to float for numerical analysis.

    - Handled missing values and corrected datatypes.

2. Univariate Analysis

    - Distribution of ratings using histograms.

    - Distribution of restaurant types using bar plots.

    - Analysis of locations, votes, and costs.

3. Bivariate Analysis

    - Explored relationship between cost and ratings.

    - Compared restaurant types vs ratings.

    - Analyzed online ordering vs ratings.

4. Multivariate Analysis

    - Correlation Analysis:

    - Heatmap showing correlation among all numerical features.

    - Barplot highlighting features most correlated with Rate.

    - Insights: e.g., votes and reviews strongly correlate with ratings, while cost has minimal effect.

# Tools & Libraries

- Pandas, NumPy for data manipulation.

- Matplotlib, Seaborn for visualization.

# conclusion:
- This EDA provides a clear understanding of Zomato restaurant ratings, costs, and types. It can help customers, restaurant owners, and analysts make informed decisions. The analysis can be extended with predictive modeling to estimate restaurant ratings based on features.