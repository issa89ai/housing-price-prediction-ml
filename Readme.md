📌 Housing Price Prediction Project

📊 Overview



This project builds a machine learning pipeline to predict house prices using the California Housing dataset. The workflow includes data preprocessing, feature engineering, model training, and performance optimization using ensemble learning techniques.



🧹 Data Preprocessing

Checked dataset structure and statistics

Handled missing values using median imputation

Converted categorical variable (ocean\_proximity) using One-Hot Encoding

Scaled numerical features using StandardScaler

🧠 Feature Engineering



Created more meaningful features from raw data:



rooms\_per\_household

bedrooms\_per\_room

population\_per\_household



Removed redundant features:



total\_rooms

total\_bedrooms

population

📈 Exploratory Data Analysis

Visualized feature distributions using histograms

Built correlation matrix to identify relationships

Found that:

median\_income is strongly correlated with house price

Several features were redundant (multicollinearity)

🤖 Models Implemented


1️⃣ Random Forest Regressor

Ensemble model using multiple decision trees

Hyperparameter tuning using GridSearchCV



👉 Best RMSE:



49219.27


2️⃣ Gradient Boosting Regressor (Initial)

Sequential learning model improving errors step-by-step



👉 Initial RMSE:



50253.31


3️⃣ Tuned Gradient Boosting Regressor ✅



Applied GridSearchCV with parameters:



n\_estimators: \[100, 200, 300]

learning\_rate: \[0.03, 0.05, 0.1]

max\_depth: \[2, 3, 4]

min\_samples\_split: \[2, 5]



👉 Best Parameters Found:



learning\_rate = 0.1

max\_depth = 4

min\_samples\_split = 5

n\_estimators = 300



👉 Final Optimized RMSE:



46770.02


📊 Model Comparison

Model	RMSE

Random Forest	49,219

Gradient Boosting (initial)	50,253

Gradient Boosting (tuned)	46,770 ✅ BEST


🔍 Key Insights

median\_income is the most important feature

Location (ocean proximity) significantly impacts price

Feature engineering improved model performance

Gradient Boosting outperformed Random Forest after tuning


🚀 Conclusion



The optimized Gradient Boosting model achieved the best performance with an RMSE of 46,770, outperforming Random Forest. This demonstrates the importance of hyperparameter tuning and model selection in machine learning workflows.



📁 Project Structure

housing-ml-project/

│

├── housing\_price\_prediction.ipynb

├── housing.csv

├── README.md

├── requirements.txt


⚙️ Requirements

pandas

numpy

scikit-learn

matplotlib


💡 Future Improvements

Try advanced models (XGBoost, LightGBM)

Perform feature selection based on importance

Deploy model as a web app (Streamlit)

Add cross-validation visualization

