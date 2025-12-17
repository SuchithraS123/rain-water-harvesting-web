# 📊 Churn Prediction and Retention Strategy

This project aims to **predict customer churn** and help businesses **retain valuable customers** by identifying risk segments and potential revenue loss. It uses machine learning for prediction and Power BI for visual insights.

---

## 📂 Project Structure
Churn-Prediction-and-Retention/
│
├── data/
│ ├── original/raw data
  |---cleaned_base.csv       
│ ├── featurized.csv
│ ├── predictions.csv   
│ └── top_retention_targets.csv
│
├── notebooks/
│ ├── 01_EDA.ipynb ← Exploratory Data Analysis
│ ├── 02_FeatureEngineering.ipynb ← Data preprocessing
│ └── 03_Modeling.ipynb ← Model training and evaluation
│
├── dashboard/
│ └── Churn_Dashboard.pbix ← Power BI dashboard
│
├── models/
│ └── churn_pipeline.joblib ← Saved ML model
│
├── README.md
└── requirements.txt


---

## 🧠 Key Steps in the Project
- **EDA:** Analyze churn behavior by customer type, payment method, contract, etc.
- **Feature Engineering:** Encode variables, handle missing data, and transform features.
- **Modeling:** Logistic Regression to predict churn probability.
- **Power BI Dashboard:** Visual insights to support business retention strategies.
- **Retention Targeting:** Identify top customers with high churn probability and revenue impact.

---

## 🧰 Tech Stack
- Python (Pandas, Numpy, Scikit-learn, Matplotlib, Seaborn, Joblib)  
- Power BI  
- Jupyter Notebook

---

## 📊 Insights from Dashboard
- Month-to-Month customers have the **highest churn**.  
- Electronic Check users are **high-risk**.  
- High-value customers with short tenure should be targeted for retention offers.

---

## 🧑‍💻 How to Run
```bash
# 1. Clone the repo
git clone https://github.com/SuchithraS123/Churn-Prediction-and-Retention.git

# 2. Navigate to the folder
cd Churn-Prediction-and-Retention

# 3. Install dependencies
pip install -r requirements.txt

# 4. Open Jupyter Notebook
jupyter notebook
---

## 🧠 Model Information
- Model: Logistic Regression
- Output File: `predictions.csv`
- Saved model: `models/churn_pipeline.joblib`

---

👩 Author

Suchithra
📧 suchithrasuchi609@gmail.com