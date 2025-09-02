

# Diamond Price Prediction

## Introduction

This project focuses on predicting diamond prices using supervised machine learning techniques. Various regression models are trained and evaluated to determine the most accurate approach for predicting prices based on features such as carat, cut, color, clarity, and dimensions.

---

## Objectives

* Analyze and explore the diamond dataset.
* Preprocess categorical and numerical data.
* Engineer additional features to improve predictions.
* Train and tune multiple regression models.
* Evaluate models using standard performance metrics.
* Compare results to identify the best-performing model.

---

## Dataset

* **Source**: Kaggle Diamonds Dataset
* **Rows**: 53,940
* **Columns**: 10
* **Target**: `price`
* **Features**:

  * Carat
  * Cut
  * Color
  * Clarity
  * Depth
  * Table
  * Dimensions (x, y, z)

---

## Methodology

### Data Preprocessing

* Encoding categorical variables (`cut`, `color`, `clarity`).
* Creating a new feature `volume = x * y * z`.
* Removing missing or invalid records.
* Dropping redundant columns.

### Exploratory Data Analysis

* Correlation heatmap to study relationships.
* Scatter plots to visualize carat vs price.
* Distribution and count plots to analyze data spread.
* Pair plots for feature interaction analysis.

### Models Used

* Linear Regression (baseline).
* Random Forest Regressor (with hyperparameter tuning).
* XGBoost Regressor (with hyperparameter tuning).

### Evaluation Metrics

* Mean Squared Error (MSE).
* Root Mean Squared Error (RMSE).
* R² Score.



## Results

* **Linear Regression**: Moderate accuracy, underperformed compared to advanced models.
* **Random Forest Regressor**: High accuracy, significant improvement after tuning.
* **XGBoost Regressor**: Best overall performance with strong predictive power.



## Tools and Libraries

* **pandas, numpy**: Data handling and numerical operations.
* **matplotlib, seaborn**: Visualizations and exploratory analysis.
* **scikit-learn**: Data preprocessing, model training, evaluation, tuning.
* **xgboost**: Gradient boosting regression.



## How to Run

### Install dependencies

```bash
pip install scikit-learn==1.3.0 xgboost==1.7.6 pandas numpy matplotlib seaborn
```

### Run the notebook

1. Clone this repository.
2. Open `diamond_price_prediction.ipynb` in Jupyter Notebook or VS Code.
3. Run all cells to reproduce the analysis and results.

---


