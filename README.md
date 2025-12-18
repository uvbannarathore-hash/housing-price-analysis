#🏠 Housing Price Analysis (Exploratory Data Analysis)

##📌 Project Overview:

This project performs exploratory data analysis (EDA) on a real-world housing price dataset to understand the key factors that influence house prices.
Using Pandas, NumPy, Matplotlib, and Seaborn, the analysis focuses on price distribution, feature relationships, outlier detection, and neighborhood-based insights.
The goal is to generate actionable insights that can support:

Real estate pricing decisions

Property valuation

Buyer and investor analysis

##📂 Dataset
Link: 
https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data?select=train.csv

Source: Kaggle – House Prices: Advanced Regression Techniques
File Used: train.csv
Records: 1460 houses
Target Variable: SalePrice

## Key Features Analyzed

Overall Quality (OverallQual)
Ground Living Area (GrLivArea)
Total Basement Area (TotalBsmtSF)
Garage Capacity (GarageCars)
Neighborhood
Year Built & House Age
Bedrooms & Bathrooms


##🛠️ Tools & Libraries

Python
Pandas – data manipulation
NumPy – statistical analysis
Matplotlib – plotting
Seaborn – advanced visualizations

##🔍 Project Workflow
1️⃣ Data Understanding

Inspected dataset structure (head, info, describe)
Checked shape and datatypes
Identified missing values

2️⃣ Data Cleaning

Dropped columns with excessive missing values:
Alley, PoolQC, Fence, MiscFeature, FireplaceQu, MasVnrType, LotFrontage
Filled missing numerical values using median
Filled missing categorical values using mode
Verified no remaining null values

3️⃣ Feature Engineering

New features created to improve analysis:
HouseAge = YrSold - YearBuilt
Total_Area = TotalBsmtSF + GrLivArea
Price_per_sqft = SalePrice / Total_Area
Log transformations:
SalePrice_Log
Total_Area_Log

4️⃣ Statistical Analysis

Using NumPy:
Mean, Median, Standard Deviation
Percentiles (25th, 75th)
Skewness analysis
Z-score based outlier detection
Identified houses in the top 10% price range

5️⃣ Exploratory Data Analysis (EDA)

📊 Distribution Analysis
SalePrice distribution (histogram + KDE)
Total Area distribution
Log-transformed distributions to reduce skewness

📈 Relationship Analysis
SalePrice vs Living Area
SalePrice vs Overall Quality
SalePrice vs Garage Capacity
SalePrice vs House Age

🏘️ Neighborhood Analysis
Average SalePrice by neighborhood
Top 10 most expensive neighborhoods
Neighborhood-wise price spread (boxplots)

🔗 Correlation Analysis
Correlation heatmap of numerical features
Pairplot of top influential features

📊 Visual Outputs:
Key visualizations are saved in:
/visuals/

This image summarizes:
Price distribution
Feature–price relationships
Neighborhood price comparison
Correlation insights

##💡 Key Insights

Overall Quality and Living Area have the strongest impact on house prices
House prices are right-skewed with notable high-value outliers
Certain neighborhoods consistently command premium prices
Newer houses tend to sell at higher prices, but quality matters more than age
Garage capacity and bathrooms influence price more than bedrooms

## 📁 Project Structure
housing-price-analysis/
│
├── data/
│   └── train.csv
│
├── notebooks/
│   └── House_Price_Analysis.ipynb
│
├── visuals/
│   └── price_plots.png
│
├── requirements.txt
└── README.md

##🚀 Future Enhancements

Build a machine learning model for price prediction
Perform feature selection
Neighborhood-level investment analysis
Price recommendation system
