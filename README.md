# Sales-Predictions-ML-Project
# 📈 Sales Prediction using Machine Learning

Predicting product sales based on advertising expenditure using **Linear Regression**.

---

## Overview

Sales forecasting plays an important role in helping businesses optimize marketing budgets and improve decision-making. This project predicts product sales using advertising expenditure across three different marketing channels:

- TV
- Radio
- Newspaper

Using historical advertising data, a **Linear Regression** model is trained to estimate future sales based on marketing investments.

---

## Objectives

- Analyze advertising expenditure data.
- Identify which advertising medium contributes the most to sales.
- Build a machine learning model to predict sales.
- Evaluate the performance of the prediction model.

---

## Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Dataset

The dataset contains advertising expenditure across three media channels along with corresponding product sales.

### Features

| Feature | Description |
|----------|-------------|
| TV | TV advertising expenditure |
| Radio | Radio advertising expenditure |
| Newspaper | Newspaper advertising expenditure |
| Sales | Product sales (Target Variable) |

---

## Project Workflow

### 1. Import Required Libraries

- Pandas
- NumPy
- Matplotlib
- Scikit-learn

### 2. Load Dataset

Read the advertising dataset into a Pandas DataFrame.

### 3. Exploratory Data Analysis

The project performs:

- Average TV advertising expenditure
- Correlation between Radio advertising and Sales
- Identification of the advertising medium with the highest impact on sales

### 4. Data Preprocessing

- Missing value handling using **SimpleImputer**
- Feature selection
- Train-Test Split

### 5. Model Training

A **Linear Regression** model is trained using the advertising expenditure as input features.

### 6. Prediction

The trained model predicts sales on unseen test data.

### 7. Visualization

A scatter plot compares:

- Actual Sales
- Predicted Sales

---

## Business Insights

- TV advertising has the highest impact on product sales.
- Radio advertising shows a moderate positive relationship with sales.
- The model can help estimate future sales based on advertising budgets.



---

## Installation

Clone the repository

```bash
git clone https://github.com/your-username/Sales-Prediction.git
```

Move into the project directory

```bash
cd Sales-Prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
SalesPrediction.ipynb
```

Run all cells.

---

## Results

- Successfully built a Linear Regression model for sales prediction.
- Identified **TV advertising** as the most influential marketing channel.
- Visualized the relationship between actual and predicted sales.
- Demonstrated how machine learning can support marketing decisions.

---

## Future Improvements

- Deploy the model using FastAPI or Flask.
- Build an interactive dashboard using Streamlit.
- Compare Linear Regression with Random Forest and XGBoost.
- Perform hyperparameter tuning.
- Use larger real-world marketing datasets.

---

## Learning Outcomes

Through this project, I gained practical experience in:

- Data preprocessing
- Missing value handling
- Exploratory Data Analysis (EDA)
- Correlation analysis
- Linear Regression
- Model evaluation
- Data visualization
- Business-oriented sales forecasting

---
