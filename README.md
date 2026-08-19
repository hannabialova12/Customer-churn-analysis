# Customer Churn Prediction in the Telecom Industry

## Project Description
This project helps a telecom company find customers who want to leave and keep them with discounts and special offers. I built machine learning models that predict if a user will churn. The project includes the full workflow: from data cleaning and finding hidden patterns to tuning model parameters and analyzing the main reasons for customer churn.


---

## Exploratory Data Analysis (EDA)
During the data analysis, I found and handled important features of the dataset:
* **Extreme class imbalance:** The target variable contains **88.3% of churned customers (Churn = Yes) and 11.7% of remaining customers**.
* **Multicollinearity:** The `TotalCharges` feature had a high correlation with `Tenure` (coefficient 0.89). To make linear models work stably, I removed `TotalCharges` from the features.
* **Customer lifetime analysis (Tenure):** The distribution graph showed that the first 8 months are the most critical period. This is when the mass churn of new users happens. Customers who stay with the company for more than a year become loyal and leave less often.
* **Monthly charges analysis (Monthly Charges):** The payment distribution showed that customers with high bills (expensive plans) leave much more often. High service cost is one of the main reasons for leaving the company.


---

## Power BI Dashboard

I created an interactive Power BI dashboard to analyze customer churn and explore churn patterns across different customer segments.

The dashboard includes:

* Overall customer churn distribution and key KPIs.
* Churned customers by Internet Service, Contract Type, Tenure Group, Age Group, Monthly Charges, and Gender.
* Interactive filters for customer segmentation.


---

### Dashboard Preview

![Customer Churn Power BI Dashboard](images/powerbi_dashboard.png)

The dashboard allows users to explore churn patterns across different customer segments using interactive filters.


---

## Pipeline and Modeling
To prevent **data leakage**, I used the `Pipeline` from the `scikit-learn` library to perform `StandardScaler` feature scaling.

I built and tested the following models: Logistic Regression, KNeighborsClassifier, Decision Tree and Random Forest.

---

### Model Comparison Results:

| Модель | Accuracy | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline (Dummy) | 0.885 | 0.885 | 1.000 | 0.939 | 0.500 | 0.885 |
| Logistic Regression (Balanced) | 0.855 | 0.993 | 0.842 | 0.911 | 0.957 | 0.995 |
| Logistic Regression (Not Balanced) | 0.910 | 0.934 | 0.966 | 0.950 | 0.952 | 0.994 |
| KNeighbors | 0.935 | 0.956 | 0.972 | 0.964 | 0.907 | 0.979 |
| Decision Tree | 0.970 | 1.000 | 0.966 | 0.983 | 0.982 | 0.997 |
| **Random Forest** | **0.975** | **1.000** | **0.972** | **0.986** | **0.987** | **0.999** |

I chose **Random Forest** as the final model because it showed the best balance of metrics for business when optimized by F1-score. The model learned to separate customers well, giving perfect precision (Precision = 1.000) while finding 97.2% of real churn (Recall = 0.972). The high reliability of the algorithm is also confirmed by threshold-independent metrics: ROC-AUC is 0.987, and the strict PR-AUC score reached a nearly perfect 0.999.


---

## Feature Importance
The feature importance analysis using **SHAP (SHapley Additive exPlanations)** showed that a churning customer's profile depends on their services, not their demographics (age and gender do not affect it):

1. **Tenure (Lifetime):** The most critical factor. The less time a customer spends with the company, the higher the risk of them leaving.
2. **Contract Type:** Month-to-month contracts do not keep customers. One-year and two-year commitments are more effective at preventing churn.
3. **No Internet:** Customers without internet services (who only have a home phone) leave unusually often because it is easier for them to switch to competitors.
4. **High Bill:** Expensive tariff plans are the main trigger for ending the contract.


---

## Recommendations for business:
1. Customers tend to leave the company during their first few months. Marketers should introduce a loyalty program for new customers, such as bonuses or cashback that increase every month.
2. Clients with month-to-month payments lack long-term obligations and can easily churn. The business can highlight the benefits of a one-year contract (for example: the monthly fee is 2,500, but with an annual contract, it drops to 1,900 per month, saving the customer 7,200).
3. Develop retention-focused pricing for customers with high monthly charges. If a customer pays a lot because they use multiple separate services, bundle all these services into a single discounted tariff.
4. Customers without internet services exhibit high churn rates. It is recommended to sell standalone services with internet access. Propose low-cost internet to these clients—even if the profit margin on the internet itself is zero, it will help retain the customer base.

---

## How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/hannabialova12/Customer-churn-analysis.git
   ```
2. Install the required libraries:
   ```bash
   pip install pandas matplotlib seaborn scikit-learn shap joblib
   ```
3. Open and run the Jupyter notebook:
   ```bash
   cd customer-churn-analysis
   jupyter notebook customer-churn-analysis.ipynb
   ```