
---

# 📊 Customer Churn Prediction using Machine Learning

## 🔍 Project Overview

Customer churn is a critical problem for subscription-based businesses. Losing existing customers directly impacts revenue and growth.

This project builds an end-to-end machine learning pipeline to predict whether a customer is likely to churn using the Telco Customer Churn dataset.

The primary objective was not just to maximize accuracy, but to reduce false negatives — meaning to identify as many at-risk customers as possible and minimize revenue loss.

---

## 📁 Dataset

**Telco Customer Churn Dataset**

* Each row represents one customer
* Target variable: `Churn` (Yes / No)
* Features include:

  * Demographic information
  * Contract type
  * Tenure
  * Monthly charges
  * Service subscription details

---

## 🛠️ Tech Stack

* Python
* pandas, numpy – data processing
* matplotlib, seaborn – visualization
* scikit-learn – preprocessing, modeling, evaluation
* joblib – model persistence

---

# ⚙️ Project Workflow

---

## 1️⃣ Data Inspection & Cleaning

* Loaded dataset using pandas
* Checked structure, data types, and missing values
* Removed null records
* Dropped `customerID` (non-informative identifier)

---

## 2️⃣ Preprocessing

* Encoded categorical variables using Label Encoding
* Separated features and target variable
* Split data into 80% training and 20% testing
* Applied `StandardScaler` for feature normalization

---

## 3️⃣ Exploratory Data Analysis (EDA)

* Analyzed churn distribution (slight class imbalance observed)
* Identified key patterns:

  * Month-to-month contracts had higher churn
  * Customers with lower tenure churned more frequently
  * Higher monthly charges correlated with higher churn

---

# 🤖 Model Development

---

## 🔹 Logistic Regression (Baseline)

Chosen because:

* Suitable for binary classification
* Interpretable
* Easy to connect model results to business decisions

### Baseline Results (Threshold = 0.5)

* Accuracy: **0.82**
* AUC: **0.86**
* Recall (Churn class): **0.57**

Observation:
The model performed well overall, but recall for churn customers was relatively low. Many churn cases were being missed.

---

## 🔹 Threshold Optimization

Since missing a churn customer leads to revenue loss, the decision threshold was reduced from **0.5 to 0.35**.

### Updated Results (Threshold = 0.35)

* Accuracy: **0.79**
* Recall (Churn class): **0.75**

This significantly reduced false negatives and improved the model’s usefulness from a business perspective.

---

## 🔹 Hyperparameter Tuning

Performed GridSearchCV on Logistic Regression by tuning the regularization parameter `C` using 5-fold cross-validation and optimizing for recall.

Result:
No significant improvement over baseline, indicating the default configuration was already near optimal.

---

## 🔹 Random Forest (Model Comparison)

To evaluate whether a non-linear model would perform better, Random Forest was trained and tested.

### Random Forest Results

* Accuracy: **0.80**
* AUC: **0.83**
* Recall (Churn class): **0.49**

Observation:
Random Forest did not outperform Logistic Regression on this dataset in terms of AUC or recall.

---

# 📊 Model Comparison

| Model                      | Accuracy | AUC  | Recall (Churn) |
| -------------------------- | -------- | ---- | -------------- |
| Logistic Regression (0.5)  | 0.82     | 0.86 | 0.57           |
| Logistic Regression (0.35) | 0.79     | 0.86 | **0.75**       |
| Random Forest              | 0.80     | 0.83 | 0.49           |

---

# 🏆 Final Model Selection

**Selected Model:** Logistic Regression with optimized threshold (0.35)

Reason:

* Highest recall for churn customers
* Best AUC score
* Reduced false negatives
* Strong interpretability
* Clear alignment with business objectives

---

# 📈 Feature Insights

Based on Logistic Regression coefficients and Random Forest feature importance:

* Month-to-month contracts increase churn probability
* Higher monthly charges increase churn probability
* Longer tenure significantly reduces churn probability

These insights can guide targeted retention strategies.

---

# 💼 Business Interpretation

### Cost of Prediction Errors

**False Negative (High Cost)**
Predicted as staying but actually churned → Direct revenue loss

**False Positive (Lower Cost)**
Predicted as churn but customer stays → Possible unnecessary discount

By optimizing recall, the model prioritizes reducing high-cost errors and supports proactive retention efforts.

---

# 🧠 Key Takeaways

* Threshold optimization had greater impact than switching models
* Logistic Regression outperformed Random Forest on this dataset
* Business-aligned metric selection (recall) is critical
* Model complexity does not always guarantee better performance

---

# 💾 Model Persistence

The final trained model and scaler were saved using joblib:

* `churn_model.pkl`
* `scaler.pkl`

These can be integrated into a deployment pipeline.

---

# 🔮 Future Improvements

* Incorporate class balancing techniques
* Experiment with Gradient Boosting models
* Perform additional feature engineering
* Automate optimal threshold selection
* Deploy as a REST API

---

# ✍️ Author

Niveditha

