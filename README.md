# DS.v3.2.3.5  
# 🍷 Wine Quality Analysis & Prediction (Ordinal Logistic Regression)

## 📘 Project Overview
This project investigates how various **chemical properties** of red wine influence its **quality rating**, using **Ordinal Logistic Regression (OrderedModel)** as the main modeling approach.

Unlike Ordinary Least Squares (OLS), which assumes a continuous dependent variable, **Ordinal Logistic Regression** is ideal here because **wine quality ratings are discrete and ordered categories (3–8)**.  
This approach captures both **the order and the probability** of higher or lower quality classes, offering a more realistic and interpretable model.

### The main objectives are to:
1. Understand how chemical composition relates to perceived wine quality.  
2. Identify which variables most strongly and significantly impact wine quality ratings.  
3. Build a transparent, interpretable model that aligns with the **ordered nature** of the data.

---

## 🎯 Research Questions
1. How accurately can we **predict** wine quality categories based on its chemical properties?  
2. Which **chemical features** significantly influence wine quality, and in what **direction and magnitude**?

---

## 🧪 Dataset
- **Source:** UCI Machine Learning Repository – *Wine Quality Dataset (Red Wine)*  
- **Samples:** 1,599  
- **Target Variable:** `quality` (ordinal integer from 3–8)  
- **Features:**
  - Fixed acidity  
  - Volatile acidity  
  - Citric acid  
  - Residual sugar  
  - Chlorides  
  - Free sulfur dioxide  
  - Total sulfur dioxide  
  - Density  
  - pH  
  - Sulphates  
  - Alcohol  

---

## 🧭 Workflow

### 1️⃣ Exploratory Data Analysis (EDA)
- Inspected **feature distributions**, skewness, and outliers.  
- Identified **right-skewed variables**: `chlorides`, `sulphates`, `residual sugar`, and `total sulfur dioxide`.  
- Found strong relationships among **acidity-related variables** and **density**.

### 2️⃣ Data Transformation
- Applied **log-transformations** to skewed variables:
  ```
  log_sulphates
  log_chlorides
  log_total_sulfur_dioxide
  log_residual_sugar
  ```
- Scaled features to **0–1** range for visual uniformity.

### 3️⃣ Multicollinearity Check
- Used **correlation matrix** and **VIF** to detect high correlations.  
- Strong collinearity observed between `density` and acidity variables → **density dropped** for model stability.

### 4️⃣ Train–Test Split
- Split data: **80% training**, **20% hold-out** (random_state=42).  
- Performed split **before** transformations to prevent data leakage.

### 5️⃣ Modeling – Ordinal Logistic Regression
- Implemented using `statsmodels.api.OrderedModel`.  
- Chosen link function: **logit**.  
- Estimated coefficients and thresholds representing cut-points between wine quality levels.

---

## 📊 Model Evaluation

| Metric | Description | Train | Hold-out | Interpretation |
|--------|--------------|--------|-----------|----------------|
| **Accuracy** | Classification accuracy | 0.593 | 0.569 | Moderate predictive power |
| **MAE** | Mean Absolute Error | 0.441 | 0.441 | Predictions differ by ~0.4 quality levels |

- **Confusion matrix** shows strong alignment between predicted and actual mid-range quality classes (5–6).  
- The model generalizes well without overfitting.

---

## 🔍 Key Findings

### ✅ Significant Predictors
| Variable | Sign | Effect | Interpretation |
|-----------|------|---------|----------------|
| **Alcohol** | + | Positive | Higher alcohol increases odds of higher quality |
| **Volatile acidity** | – | Negative | Higher volatility (vinegar aroma) reduces quality |
| **pH** | – | Negative | Higher pH (less acidic) lowers perceived quality |
| **log_sulphates** | + | Positive | Improves preservation and mouthfeel |
| **log_total_sulfur_dioxide** | – | Negative | Excess SO₂ harms flavor |
| **log_chlorides** | – | Negative | Higher salt concentration reduces quality |

### 🚫 Not Significant
- `citric acid`, `log_residual_sugar` — no strong impact on perceived quality.

---

## 🧩 Hypothesis Testing
- **H₁:** Higher *volatile acidity* reduces perceived wine quality.  
- **H₀:** No relationship between volatile acidity and wine quality.  
  ➤ **Result:** *H₁ supported* — volatile acidity has a **strong, statistically significant negative coefficient (p < 0.001)**.

---

## 📈 Visual Highlights
- **Box plots** and **histograms** show right-skewed distributions corrected via log transformation.  
- **Scatter plots (0–1 scaled)** clearly display outliers and variable ranges.  
- **Correlation heatmap** highlights strong dependencies among acidity measures.  
- **Predicted vs Actual plots** show stable, monotonic model performance.  
- **Confusion matrix** confirms consistent predictions near dominant quality categories (5–6).

---

## 🧮 Tools & Libraries
- **Python 3.11+**
- `pandas`, `numpy` – data handling  
- `matplotlib`, `seaborn` – visualizations  
- `scikit-learn` – scaling and evaluation metrics  
- `statsmodels` – Ordered Logistic Regression (OrderedModel)

---

## ✅ Conclusions
- Wine quality can be **moderately predicted** from measurable chemical properties.  
- **Alcohol** and **sulphates** raise perceived quality, while **volatile acidity**, **SO₂**, and **chlorides** lower it.  
- The **ordinal regression** approach captures the ordered nature of wine ratings more effectively than OLS.  
- The model achieves good interpretability with balanced accuracy and generalization.

---

## 🔮 Future Work
- Test **non-linear ordinal models** (Random Forest, XGBoost).  
- Introduce **interaction terms** (e.g., alcohol × acidity).  
- Apply **cross-validation** for more robust performance metrics.  
- Extend to **white wine dataset** for comparative analysis.

---

## 📂 Repository Structure
```
WineQuality_Explanatory.ipynb            # Main analysis notebook (Ordinal Model)
README.md                        # Project documentation
data/                            # Dataset folder (if included)
```

---

## ✍️ Author
**Karolis Vaivada**  
Data Science & AI Learner
