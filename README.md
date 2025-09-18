# Comparative-Analysis-of-Regression-Models

**Comparative Analysis of Regression Models for COVID-19 Prediction**

This repository contains the research, source code, and analysis for the MSc Computer Science (Data Science) project:
"Comparative Analysis of Regression Models for COVID-19 Prediction" by Balaji Sitapathy.

The study evaluates the performance of Support Vector Regression (SVR), Polynomial Regression (PR), and Bayesian Ridge Regression (BRR) for forecasting COVID-19 cases using the Johns Hopkins University (JHU) Global COVID-19 Time Series dataset.

**📌 Project Overview**

The COVID-19 pandemic posed significant challenges globally, requiring accurate prediction models to guide decision-making and resource allocation.
This project:

Preprocesses JHU time-series data of confirmed cases, deaths, and recoveries.

Applies feature engineering (daily increments, moving averages, mortality rates).

Implements and compares SVR, PR, and BRR regression models.

Uses K-Fold Cross Validation for robust model evaluation.

Assesses model performance with Mean Absolute Error (MAE) and Mean Squared Error (MSE).

**⚙️ Methodology**

Data Source:
Johns Hopkins University (JHU) CSSE COVID-19 dataset
👉 CSSEGISandData/COVID-19

**Preprocessing:**

Clean and normalize time-series data

Convert dates into numerical features (days since Jan 22, 2020)

Calculate moving averages and daily increments

**Models Implemented:**

Support Vector Regression (SVR)

Polynomial Regression (PR)

Bayesian Ridge Regression (BRR)

**Evaluation:**

K-Fold Cross Validation

Metrics: MAE, MSE

**📊 Results Summary**

Linear Regression baseline: MAE ≈ 52,206; MSE ≈ 4.05e9

Support Vector Regression: MAE ≈ 108,484; MSE ≈ 2.05e10

Bayesian Ridge Regression: MAE ≈ 107,052 (close to K-Fold baseline of ≈ 99,626)

Polynomial Regression: Performance varied depending on polynomial degree, with better results in localized contexts.

➡️ Findings highlight Linear/Polynomial Regression models often outperform SVR for COVID-19 case predictions in this dataset, though results vary by region and data characteristics.

**🚀 Getting Started**

**Prerequisites**

Ensure you have Python 3.8+ installed with the following libraries:

pip install pandas numpy matplotlib scikit-learn

Running the Code

**Clone the repository and run the notebooks:**

git clone https://github.com/yourusername/covid19-regression-analysis.git

cd covid19-regression-analysis/notebooks
jupyter notebook

**📑 Documentation**

**📄 Full report:** report/REPORT.pdf

**📒 Assessment notebook (HTML export)**: notebooks/Assessment.html

**🖼️ Figures and plots generated are stored in figures/.**

**🔮 Future Work**

Explore Hybrid Models (e.g., SVM + Logistic Regression) for better predictive performance.

Incorporate nonlinear kernels in SVM.

Extend analysis with deep learning (LSTM, GRU) for time-series forecasting.

Apply ensemble methods for improved robustness.

**👨‍💻 Author**

Balaji Sitapathy
MSc Computer Science (Data Science)
University of Wolverhampton

**📜 License**

This project is licensed under the MIT License – see the LICENSE
 file for details
