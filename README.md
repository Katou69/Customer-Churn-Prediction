# 🏦 Bank Customer Churn Prediction
**A Business-Centric Machine Learning Approach | Kaggle Playground Series**

Predicting customer churn is one of the most critical challenges for financial institutions. In this project, I used the **Kaggle Playground Series (S4E1)** dataset to build a model that identifies customers at high risk of leaving the bank.

## 📌 Project Overview
The goal is to predict if a customer will churn (binary classification). From a business perspective, the cost of acquiring a new customer is significantly higher than retaining an existing one. Therefore, I prioritized **Recall** (identifying as many potential churners as possible) to maximize the effectiveness of retention campaigns.

### Key Results
* **Maximum Recall:** Achieved **96% recall** using custom probability threshold tuning.
* **Model Selection:** Compared Logistic Regression, Random Forest, and XGBoost.
* **Feature Engineering:** Created domain-specific features to capture behavioral trends.

## 🛠️ Technical Stack
* **Language:** Python
* **Libraries:** Pandas, NumPy, Scikit-Learn, XGBoost
* **Visualization:** Matplotlib, Seaborn
* **Environment:** Jupyter Notebook

## 💡 Feature Engineering & Data Prep
To improve the model's ability to distinguish churners, I implemented:
* **Custom Indicators:** Engineered `HighCostFiber` to flag users with high-maintenance/high-cost service patterns.
* **Tenure Analysis:** Created `NewCustomer` flags to identify early-exit risks.
* **Preprocessing:** Handled missing values and used `StandardScaler` to normalize numerical data for model stability.

## 📈 Model Performance & Tuning
While the initial models performed well on overall accuracy, they missed many churners (low recall). I shifted the focus to the **Precision-Recall Curve** and adjusted the classification threshold.

| Metric | Random Forest (Default 0.5) | Random Forest (Optimized 0.3) |
| :--- | :--- | :--- |
| **Recall (Churners Found)** | 48% | **96%** |
| **Precision** | 76% | 44% |
| **ROC-AUC** | 0.88 | 0.88 |

**Strategic Decision:** By lowering the threshold to **0.3**, the model successfully identifies 96% of customers who are actually leaving. This ensures the business doesn't miss at-risk accounts, even if it means some loyal customers receive retention offers by mistake.

## 🔍 Key Insights
1. **Age:** Older customers show a higher tendency to churn compared to younger demographics.
2. **Active Membership:** Customers who are not "Active Members" are significantly more likely to leave the bank.
3. **Product Usage:** Customers with only one product have a much higher churn rate than those with multiple services.

## 🚀 How to Run
1. Clone this repository.
2. Install the required dependencies:
   ```bash
   pip install pandas numpy scikit-learn xgboost matplotlib seaborn
