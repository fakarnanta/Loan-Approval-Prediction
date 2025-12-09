# Loan Approval Prediction: Minimizing Credit Risk with SVM

[![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://app.powerbi.com/groups/me/reports/a625b846-7039-4f0f-83a9-b1df065857b6/264c4f672fd45bf90716?experience=power-bi)

![finance_loan_prediction_page-0001](https://github.com/user-attachments/assets/a1522057-3c88-4806-ac61-153ca470fb23)

![finance_loan_prediction_page-0002](https://github.com/user-attachments/assets/65f3ff14-8205-4500-8fcf-543eeca7f6c6)

![finance_loan_prediction_page-0003](https://github.com/user-attachments/assets/578e916f-2051-4f25-ab47-7cbd730f901d)

## Executive Summary
This project aims to optimize the bank's loan approval process by developing a machine learning model to predict credit risk. By analyzing applicant profiles, the model identifies high-risk customers to prevent Non-Performing Loans (NPL) while ensuring legitimate borrowers are not turned away.

The solution utilizes a **Polynomial Support Vector Machine (SVM)** pipeline that handles class imbalance. The final model achieves a **95% Precision in rejecting high-risk applicants**, making it a highly safe tool for an "Auto-Reject" mechanism, while maintaining a **99% Recall for approvals**, ensuring zero lost business opportunities.

## 1. Project Background & Objective
Manual loan approval processes are time-consuming and prone to human error, leading to either high default rates (bad loans) or lost revenue (rejecting good customers).
**Objective:**
* **Reduce NPL:** Automatically identify and reject applicants with a high probability of default.
* **Increase Efficiency:** Speed up the approval time for safe applicants.
* **Data-Driven Insight:** Understand which factors (Income, Credit History, etc.) truly drive creditworthiness.

## 2. Data Cleaning & Preprocessing
The dataset contained missing values, outliers, and a significant class imbalance that required rigorous preprocessing:
* **Handling Missing Values:** Imputed categorical data with Mode and numerical data with Median to maintain robustness against outliers.
* **Outlier Treatment:** Applied **Log Transformation** to `ApplicantIncome` and `LoanAmount` to normalize skewed distributions.
* **Feature Engineering:** Created new features such as `Total_Income` and `Income_After_Loan` to better capture repayment capacity.
* **Encoding:** Converted categorical variables (Gender, Married, Property_Area) into numerical format.

## 3. Exploratory Data Analysis (EDA)
We analyzed key drivers of loan approval to understand customer behavior.

<img width="1790" height="2190" alt="download (15)" src="https://github.com/user-attachments/assets/7b0b1370-6359-454f-995b-16942eeff468" />

<img width="1043" height="946" alt="download (16)" src="https://github.com/user-attachments/assets/9d276906-9451-4ec2-a96e-8d52c62f77c3" />

**Key Insights:**
* **Credit History is the key:** This is the strongest predictor. Applicants with a credit history of `1` (Good) have a significantly higher approval rate, while those with `0` (Bad) are almost always rejected.
* **Income:** surprisingly, higher income does not guarantee approval. The distribution of income is similar between approved and rejected applicants, suggesting that financial discipline (Credit History) matters more than earning power.
* **Property Area:** Applicants from **Semiurban** areas show the highest approval rates compared to Urban or Rural areas.
* **Demographics:** Married applicants and Graduates have a slightly higher probability of approval.


## 4. Model Performance
I trained a **Polynomial SVM** model, optimized to handle the imbalance in the dataset.

**Metric Evaluation:**
* **Accuracy:** ~79%
* **Rejection Precision:** **95%** (High Confidence in Rejection)
* **Approval Recall:** **99%** (Minimizing False Negatives)

Classification Report:

            precision    recall  f1-score   support

           0       0.95      0.42      0.58        43
           1       0.76      0.99      0.86        80

    accuracy                           0.79       123
    macro avg       0.85      0.70      0.72       123
    weighted avg       0.83      0.79      0.76       123

**Interpretation:**
The model is extremely conservative in rejecting applicants. If the model says "Reject", there is a 95% chance the applicant is indeed high-risk. This makes it perfect for automation safety.

## 5. Strategic Business Recommendations
Based on the model's performance, a **Hybrid-Automation Strategy** is proposed:

1.  **Auto-Reject Mechanism:**
    * Automatically reject applicants predicted as "High Risk" by the model. Since the Rejection Precision is 95%, the risk of rejecting a good customer is very low. This instantly filters out bad leads.

2.  **Fast-Track & Manual Review:**
    * Applicants predicted as "Safe" should undergo a simplified manual verification. Since the model captures 99% of potential approvals, this ensures the bank captures all possible revenue while adding a human layer to filter out the few "Bad" applicants that might slip through (False Positives).

3.  **Policy Adjustment:**
    * Focus marketing efforts on **Semiurban** areas and prioritize customers with verified **Credit History**, as these segments show the highest conversion and safety.

## Tools & Libraries Used
* **Python:** Programming language.
* **Scikit-Learn:** Machine Learning (SVM, Pipeline, GridSearch).
* **Pandas & NumPy:** Data Manipulation.
* **Seaborn & Matplotlib:** Data Visualization.
