📊 Customer Churn Prediction using Logistic Regression
🔍 Project Overview

Customer churn is a key challenge for subscription-based businesses. This project builds a machine learning model to predict whether a customer is likely to leave the company based on demographic details and service usage patterns. The objective is to help businesses take early, data-driven retention actions.

📁 Dataset

Telco Customer Churn Dataset

👤 Each row represents one customer

🎯 Target variable: Churn (Yes / No)

🧾 Features include demographics, account details, and subscribed services

🛠️ Tools & Technologies

🐍 Python

📦 pandas, numpy – data handling

📊 matplotlib, seaborn – visualization

🤖 scikit-learn – preprocessing, model building, evaluation

⚙️ Project Workflow
1️⃣ Data Loading & Inspection

Loaded dataset using pandas

Checked structure, data types, and missing values

Removed non-informative identifier columns

2️⃣ Data Cleaning & Preprocessing

Handled missing values

Encoded categorical variables using Label Encoding

Split data into features and target variable

Applied train-test split (80% training, 20% testing)

Scaled features using StandardScaler

3️⃣ Exploratory Data Analysis (EDA)

Analyzed churn distribution

Checked whether the dataset is balanced or imbalanced

4️⃣ Model Building

Built a Logistic Regression model for churn prediction

Chosen due to:

✔️ Suitability for binary classification

✔️ Interpretability

✔️ Business-friendly insights

5️⃣ Model Evaluation

Evaluated model performance using:

✅ Accuracy score

✅ Precision, Recall, F1-score

✅ Confusion matrix visualization

📈 Results

The Logistic Regression model predicts customer churn with reasonable accuracy. Evaluation metrics and the confusion matrix help understand correct predictions and model errors.

💼 Business Impact

This model helps organizations:

🚨 Identify customers at risk of churn

🎯 Take preventive actions such as offers or personalized services

📉 Reduce customer loss and improve retention

🧠 Conclusion

This project demonstrates a complete machine learning workflow, including data cleaning, preprocessing, feature scaling, model training, and evaluation. It highlights how Logistic Regression can be used to solve real-world business problems like customer churn prediction.

🔮 Future Improvements

🔄 Try multiple machine learning models for comparison

⚙️ Perform hyperparameter tuning

⚖️ Handle class imbalance if present

🌐 Deploy the model using a web application

✍️ Author

Niveditha