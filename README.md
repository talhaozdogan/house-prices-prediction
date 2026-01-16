# King County House Price Prediction

A comprehensive machine learning project that predicts house prices in King County, Washington using various regression models and deep learning techniques.

## 📋 Overview

This project analyzes the King County House Sales dataset to build and compare multiple predictive models for real estate pricing. The analysis includes extensive exploratory data analysis, feature engineering, and model comparison to identify the best approach for price prediction.

## 🎯 Key Features

- **Exploratory Data Analysis (EDA)**: Comprehensive analysis including geographic visualizations, correlation studies, and outlier detection
- **Feature Engineering**: Creation of meaningful features from raw data to improve model performance
- **Multiple Model Comparison**: Implementation and evaluation of 6 different models:
  - Linear Regression (with Ridge and Lasso variants)
  - Decision Tree Regressor
  - Random Forest Regressor
  - XGBoost
  - Neural Network (MLP)
  - Transformer-based model

## 📊 Dataset

The dataset contains house sale prices for King County, including Seattle, for homes sold between May 2014 and May 2015. It includes 21,613 records with features such as:

- Square footage (living space, lot, basement)
- Number of bedrooms and bathrooms
- Location (latitude, longitude, zipcode)
- Property condition and grade
- Year built and renovated
- Waterfront status and view quality

## 🛠️ Technologies Used

- **Python 3.x**
- **Data Processing**: Pandas, NumPy
- **Visualization**: Matplotlib, Seaborn, Contextily (for geographic maps)
- **Machine Learning**: Scikit-learn, XGBoost
- **Deep Learning**: Neural Networks, Transformers
- **Geospatial**: GeoPandas, Shapely

## 📁 Project Structure

```
├── final_code.ipynb    # Main Jupyter notebook with full analysis
├── kc_house_data.csv   # Dataset
└── README.md           # Project documentation
```

## 🚀 Getting Started

### Prerequisites

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost contextily geopandas shapely
```

### Running the Analysis

1. Clone this repository
2. Open `final_code.ipynb` in Jupyter Notebook or VS Code
3. Run all cells to reproduce the analysis

## 📈 Results

The project compares models using the following metrics:
- **R² Score**: Measures the proportion of variance explained
- **RMSE**: Root Mean Squared Error
- **MAE**: Mean Absolute Error

## 👥 Authors

- Talha Özdoğan
- Mete Damar

## 📄 License

This project is part of CMPE 481 coursework at university.

## 🙏 Acknowledgments

- King County House Sales dataset
- CMPE 481 Course instructors
