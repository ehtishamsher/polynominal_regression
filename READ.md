# 📉 Polynomial Regression Analysis

A machine learning project demonstrating **Polynomial Regression** — an extension of linear regression that models non-linear relationships by transforming input features into higher-degree polynomial terms. Includes a side-by-side comparison of Linear vs Polynomial Regression performance.

---

## 📁 Project Structure

```
polynominal_regression/
│
└── polynominal_regression.ipynb    # Full analysis and model comparison notebook
```

---

## ⚙️ How It Works

1. **Data Visualization** — Plotted raw data to identify a non-linear pattern that a straight line cannot capture
2. **Linear Regression Baseline** — Trained a standard `LinearRegression` model and measured its performance as a baseline
3. **Polynomial Feature Transformation** — Used `PolynomialFeatures` from Scikit-learn to generate degree-2 and degree-3 features
4. **Polynomial Model Training** — Fitted a regression model on the transformed features to capture the curve
5. **Model Comparison** — Compared R² Score and RMSE for both models and visualized the fits side by side

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Python 3 |
| ML Library | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib |
| Notebook | Jupyter Notebook |

---

## 🔧 How to Run Locally

```bash
# 1. Clone the repository
git clone https://github.com/ehtishamsher/polynominal_regression.git
cd polynominal_regression

# 2. Install dependencies
pip install pandas numpy matplotlib scikit-learn jupyter

# 3. Launch the notebook
jupyter notebook polynominal_regression.ipynb
```

---

## 📊 Model Details

- **Algorithm:** Polynomial Regression (via `PolynomialFeatures` + `LinearRegression`)
- **Comparison:** Linear Regression vs Polynomial Regression
- **Degrees Tested:** 2, 3
- **Evaluation Metrics:** R² Score, RMSE

---

## 🎯 Key Learnings

- Why linear regression fails on non-linear data
- How `PolynomialFeatures` transforms input to capture curves
- The bias-variance tradeoff — underfitting vs overfitting
- Choosing the right polynomial degree for a dataset

---

## 👤 Author

**Muhammad Ehtisham Khan**  
[GitHub](https://github.com/ehtishamsher) · [LinkedIn](https://www.linkedin.com/in/mohdehtishamkhan/)
