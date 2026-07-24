# 📊 Customer Churn Prediction

A Machine Learning project that predicts whether a customer is likely to leave (churn) a company based on customer behavior and demographic data. This project includes data analysis, visualization, preprocessing, model training, evaluation, and prediction.

---

## 🚀 Project Overview

Customer churn prediction helps businesses identify customers who are likely to stop using their services. By predicting churn early, companies can improve customer retention through targeted strategies.

This project performs:

- Data Loading & Exploration
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Feature Scaling
- Machine Learning Model Training
- Model Evaluation
- Best Model Selection
- Sample Predictions

---

## 📂 Project Structure

```
Customer-Churn-Prediction/
│
├── CUSTOMER_CHURN_PREDICTION.ipynb
├── customer_churn_dataset.csv
├── README.md
└── requirements.txt
```

---

## 📁 Dataset

The dataset contains customer-related information such as:

- Customer ID
- Age
- Gender
- Tenure
- Monthly Charges
- Total Charges
- Contract Type
- Internet Service
- Payment Method
- Other customer features
- Churn (Target Variable)

Target Variable:

- **0 → No Churn**
- **1 → Churn**

---

## 📊 Exploratory Data Analysis

The notebook performs:

- Dataset overview
- Missing value checking
- Data statistics
- Churn distribution
- Feature distributions
- Demographic analysis
- Correlation Heatmap

---

## ⚙️ Data Preprocessing

The preprocessing pipeline includes:

- Removing unnecessary columns
- Feature selection
- Train-Test Split
- Feature Scaling using **StandardScaler**

---

## 🤖 Machine Learning Models

The project trains multiple classification models and compares their performance.

Models include:

- Logistic Regression
- Decision Tree
- Random Forest
- Gradient Boosting
- XGBoost *(if installed)*

---

## 📈 Model Evaluation

Models are evaluated using:

- Accuracy
- Precision
- Recall
- F1 Score
- ROC-AUC Score
- Confusion Matrix
- Classification Report

The notebook automatically identifies the best-performing model based on the evaluation metrics.

---

## 📉 Visualizations

The project generates several visualizations including:

- Feature Distribution
- Churn Distribution
- Demographic Analysis
- Correlation Heatmap
- Confusion Matrix
- ROC Curve
- Feature Importance (Tree-based Models)

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost (Optional)
- Jupyter Notebook

---

## 📦 Installation

Clone the repository:

```bash
git clone https://github.com/yourusername/customer-churn-prediction.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

---

## ▶️ How to Run

1. Clone the repository.
2. Install the required packages.
3. Place the dataset in the project folder.
4. Open `CUSTOMER_CHURN_PREDICTION.ipynb`.
5. Run all notebook cells.

---

## 📊 Workflow

```
Dataset
   │
   ▼
Data Exploration
   │
   ▼
Data Visualization
   │
   ▼
Preprocessing
   │
   ▼
Train-Test Split
   │
   ▼
Feature Scaling
   │
   ▼
Model Training
   │
   ▼
Model Evaluation
   │
   ▼
Best Model Selection
   │
   ▼
Customer Churn Prediction
```

---

## 🎯 Future Improvements

- Hyperparameter Tuning
- Cross Validation
- SMOTE for Class Imbalance
- Model Deployment using Flask/FastAPI
- Streamlit Web Application
- Docker Support

---

## 👨‍💻 Author

**Sumit Kumar**

BCA Student | Machine Learning Enthusiast | Web Developer

GitHub: https://github.com/sumitdigitalprofile-prog

---

## ⭐ If you found this project useful

Please consider giving it a ⭐ on GitHub.
