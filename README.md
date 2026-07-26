# ₿ Bitcoin Price Prediction using Linear Regression

This project demonstrates how to build a **Linear Regression** model to predict **Bitcoin prices** using historical market data. The notebook follows a complete machine learning workflow, including exploratory data analysis, statistical testing, feature engineering, data preprocessing, model training, and regression model evaluation.

The project showcases how traditional machine learning techniques can be applied to financial time series data to estimate future Bitcoin prices.

---

# 📌 Features

- Bitcoin price prediction
- Linear Regression
- Financial data analysis
- Exploratory Data Analysis (EDA)
- Statistical hypothesis testing
- Feature engineering
- Data preprocessing
- Feature scaling
- Time series visualization
- Regression model evaluation

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Jupyter Notebook

---


# 📄 Requirements

Example `requirements.txt`:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
```

---

# 📖 Project Overview

Bitcoin is one of the most actively traded cryptocurrencies in the financial market. Predicting its price is a challenging task due to its volatility and sensitivity to market conditions.

In this project, a **Linear Regression** model is trained to estimate Bitcoin prices using historical numerical features. The notebook demonstrates the complete process of preparing financial data, training a regression model, and evaluating its predictive performance.

---

# 📊 Dataset

The notebook works with historical Bitcoin market data.

The dataset includes numerical market information such as:

- Opening price
- Closing price
- High price
- Low price
- Trading volume
- Date (Year)

These features are used to train the regression model.

---

# 🔍 Exploratory Data Analysis

Before training the model, the notebook performs exploratory data analysis to better understand the dataset.

The analysis includes:

- Dataset inspection
- Time series visualization
- Bitcoin valuation trends
- Feature exploration
- Statistical summaries

Visualizations are created using **Matplotlib** and **Seaborn** to identify patterns in historical Bitcoin prices.

---

# ⚙️ Data Preprocessing

The preprocessing pipeline includes:

- Feature selection
- Train/Test split
- Standardization using **StandardScaler**
- Preparation of training and testing datasets

Scaling the input features improves model stability and ensures that variables are on comparable scales.

---

# 📉 Machine Learning Model

The notebook uses **Linear Regression** from Scikit-learn.

The workflow includes:

- Creating a Linear Regression model
- Training the model on historical Bitcoin data
- Predicting prices on the test dataset
- Comparing predictions against actual values

Linear Regression serves as a simple and interpretable baseline model for financial forecasting.

---

# 📊 Model Evaluation

The trained model is evaluated using several regression metrics:

- **Model Score**
- **R² Score**
- **Mean Squared Error (MSE)**
- **Mean Absolute Error (MAE)**

These metrics help measure how well the regression model fits the historical Bitcoin data.

---

# ⚙️ Machine Learning Workflow

The notebook follows these steps:

1. Load the Bitcoin dataset
2. Explore and visualize the data
3. Perform statistical analysis
4. Prepare the features
5. Split the dataset into training and testing sets
6. Standardize the input variables
7. Train a Linear Regression model
8. Generate predictions
9. Evaluate model performance

---

# 🚀 Getting Started


## Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

Or install them from a requirements file:

```bash
pip install -r requirements.txt
```


---

# 🎯 Learning Objectives

This project demonstrates how to:

- Analyze financial market data
- Perform exploratory data analysis
- Apply statistical hypothesis testing
- Standardize numerical features
- Build a Linear Regression model with Scikit-learn
- Evaluate regression models using multiple performance metrics
- Apply machine learning techniques to cryptocurrency price prediction