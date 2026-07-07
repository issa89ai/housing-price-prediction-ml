# 🏠 Housing Price Prediction — Machine Learning Project

> Note: this is the exploratory modeling notebook (feature engineering, model comparison). For the deployed FastAPI/Streamlit app version, see [ml-house-price-deployment](https://github.com/issa89ai/ml-house-price-deployment).

## 📊 Overview
This project builds a machine learning pipeline to predict house prices using the **California Housing dataset**. The workflow covers data preprocessing, feature engineering, exploratory data analysis, model training, and hyperparameter optimization using ensemble learning techniques.

---

## 🧹 Data Preprocessing
- Checked dataset structure and statistics
- Handled missing values using **median imputation**
- Converted categorical variable (`ocean_proximity`) using **One-Hot Encoding**
- Scaled numerical features using **StandardScaler**

---

## 🧠 Feature Engineering
Created more meaningful features from raw data:
- `rooms_per_household`
- `bedrooms_per_room`
- `population_per_household`

Removed redundant features: `total_rooms`, `total_bedrooms`, `population`

---

## 📈 Exploratory Data Analysis
- Visualized feature distributions using histograms
- Built a correlation matrix to identify relationships
- Key finding: `median_income` is strongly correlated with house price

---

## 🤖 Models Implemented

### 1. Random Forest Regressor
- Ensemble model using multiple decision trees
- Hyperparameter tuning using GridSearchCV
- **Best RMSE: 49,219**

### 2. Gradient Boosting Regressor (Initial)
- Sequential learning model improving errors step-by-step
- **Initial RMSE: 50,253**

### 3. Tuned Gradient Boosting Regressor ✅ Best
- GridSearchCV with: `n_estimators=[100,200,300]`, `learning_rate=[0.03,0.05,0.1]`, `max_depth=[2,3,4]`, `min_samples_split=[2,5]`
- **Best Parameters:** `learning_rate=0.1`, `max_depth=4`, `min_samples_split=5`, `n_estimators=300`
- **Final RMSE: 46,770** ✅

---

## 📊 Model Comparison
| Model | RMSE |
|---|---|
| Random Forest | 49,219 |
| Gradient Boosting (initial) | 50,253 |
| Gradient Boosting (tuned) | **46,770 ✅ BEST** |

---

## 🔍 Key Insights
- `median_income` is the most important feature for price prediction
- Location (`ocean_proximity`) significantly impacts price
- Feature engineering improved model performance
- Tuned Gradient Boosting outperformed Random Forest

---

## 📂 Project Structure
housing-price-prediction-ml/
├── Housing_ML.ipynb      # Main notebook with full pipeline
├── housing.csv           # California Housing dataset
├── requirements.txt      # Required Python libraries
└── README.md

---

## ⚙️ How to Run
```bash
pip install -r requirements.txt
jupyter notebook Housing_ML.ipynb
```

---

## 💡 Future Improvements
- Try advanced models (XGBoost, LightGBM)
- Perform feature selection based on importance scores
- Deploy model as a Streamlit web app
- Add cross-validation visualization

---

## 👤 Author
**Ahmad Issa**  
Machine Learning Engineer | AI & Data Science  
[GitHub](https://github.com/issa89ai) · [LinkedIn](https://linkedin.com/in/ahmadissa)
