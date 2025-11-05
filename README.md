# 💻 Developers Hub Internship Tasks – Data Science & Machine Learning  

This repository contains all tasks completed during the **Developers Hub Virtual Internship Program** in **Data Science and Machine Learning**.  
It is divided into two major parts — each covering practical, real-world applications using Python, Machine Learning, and Data Visualization tools.  

---

## Internship Overview  

- **Internship Type:** Virtual  
- **Domain:** Data Science & Machine Learning  
- **Tools Used:** Jupyter Notebook, VS Code, Streamlit, GitHub, Kaggle  
- **Duration:** Two phases (Part I & Part II)  
- **Focus:** Data cleaning, visualization, model training, evaluation, and deployment  

---

## Repository Structure  

| Folder/Section | Description |
|----------------|-------------|
| `Part-I` | Foundational ML tasks: Data exploration, regression, and classification |
| `Part-II` | Advanced ML tasks: Clustering, time series forecasting, and dashboard development |
| `datasets/` | Real-world datasets used across different projects |
| `notebooks/` | Jupyter notebooks for each task |
| `streamlit_app/` | Streamlit web app for dashboard visualization |
| `requirements.txt` | Python dependencies for reproducibility |

---

## ⚙️ Libraries & Tools  

### Languages & Libraries
- Python 3  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  
- Streamlit  
- Plotly  
- Math  
- Warnings  

### Tools
- Jupyter Notebook  
- Visual Studio Code  
- GitHub  
- Kaggle (for datasets)  
- Streamlit Cloud (for deployment)

---

## Part I – Data Science and Machine Learning Internship Tasks  

### 📂 [Part I Repository Link](https://github.com/LaibaJawaid/Data-Science-and-Machine-Learning-Internship)

#### 🔹 Task 1: Exploring and Visualizing the Iris Dataset
- Loaded the Iris dataset using Pandas  
- Displayed structure using `.shape`, `.columns`, `.head()`  
- Visualized:
  - Scatter plots for feature relationships  
  - Histograms for distribution  
  - Box plots for outliers  
- Trained **Logistic Regression** model  
- Evaluated using **Accuracy** and **Confusion Matrix**

#### 🔹 Task 2: Credit Risk Prediction
- Loaded loan prediction dataset  
- Handled missing data  
- Encoded categorical features  
- Trained **Logistic Regression** model  
- Evaluated model using accuracy and confusion matrix  
- Visualized key feature relationships  

#### 🔹 Task 3: Customer Churn Prediction
- Dataset: Bank customer churn  
- Cleaned and encoded features (`gender`, `geography`)  
- Trained **Decision Tree Classifier**  
- Visualized feature importance  
- **Goal:** Identify customers likely to leave the bank  

#### 🔹 Task 4: Predicting Insurance Claim Amounts
- Dataset: Medical Cost Personal Dataset  
- Trained **Linear Regression** model  
- Visualized effects of BMI, Age, and Smoking Status  
- Evaluated using:
  - MAE (Mean Absolute Error)  
  - RMSE (Root Mean Square Error)

#### 🔹 Task 5: Personal Loan Acceptance Prediction
- Dataset: Bank Marketing Dataset  
- Preprocessed (handled missing values, encoded categorical features)  
- Visualized data:
  - Loan Acceptance by Job  
  - Job vs Age spread & outliers  
  - Feature Importance Plot  
- Trained **Random Forest Classifier**  
- Evaluated using:
  - Accuracy  
  - Classification Report  
  - Confusion Matrix  

---

## Insights & Learnings (Part I)

| Skill Area | Key Learnings |
|-------------|----------------|
| **Data Preprocessing** | Handling missing values, encoding categorical data, scaling features |
| **EDA** | Using Seaborn & Matplotlib for distributions, correlations, outliers |
| **Model Building** | Training regression/classification models, interpreting metrics |
| **Feature Engineering** | Identifying impactful predictors |
| **Real-World Impact** | Predicting loans, churn, and insurance costs |
| **Tools Mastery** | Hands-on practice with Python, Scikit-learn, Pandas, Jupyter |

---

## Part II – Advanced Machine Learning & Streamlit Applications  

### 📂 [Part II Repository Link](https://github.com/LaibaJawaid/DataScience-Internship-Tasks-Part-II)

#### 🔹 Task 2: Customer Segmentation Using Unsupervised Learning
- Data preprocessing: handling missing values, normalization, and feature selection  
- Conducted **EDA**  
- Applied **K-Means Clustering** for segmentation  
- Evaluated clustering using:
  - **Elbow Method**
  - **Silhouette Score**  
- Visualized customer groups in 2D/3D using **PCA** / **t-SNE**  
- Derived insights on customer behavior (high-value, discount-sensitive, frequent buyers)  
- Suggested marketing strategies per segment  

#### 🔹 Task 3: Energy Consumption Time Series Forecasting
- Conducted **time series analysis** on energy dataset  
- Decomposed into trend, seasonality, and residuals  
- Resampled data by weekdays, months, and years  
- Built forecasting models:
  - **ARIMA**
  - **PROPHET**
  - **XGBoost**  
- Compared results via **MAE** & **RMSE**  
- Visualized **Forecast vs Actuals**  
- Identified peak demand periods & optimization strategies  

#### 🔹 Task 5: Interactive Business Dashboard in Streamlit
- Designed an **interactive Streamlit dashboard** for Global Superstore Dataset  
- Added sidebar filters for interactive exploration  
- Created multiple **Plotly visualizations:**
  - Top 5 Customers by Sales → Bar Chart  
  - Segment-wise Sales & Profit → Grouped Bar Chart  
  - Sales by Region → Comparative Bar Chart  
  - Sales Trend Over Time → Line Chart  
- Developed an **end-to-end BI dashboard** with KPIs  
- **Deployment:** Configured requirements.txt & .devcontainer for Streamlit Cloud  

---

## Insights & Learnings (Part II)

| Skill Area | Key Learnings |
|-------------|----------------|
| **Data Preprocessing** | Normalization, resampling, feature selection |
| **Clustering & Unsupervised Learning** | K-Means, Elbow Method, Silhouette Score |
| **Time Series Forecasting** | ARIMA, Prophet, XGBoost |
| **Visualization & BI** | Plotly charts, interactive dashboards |
| **App Development** | Streamlit app design and deployment |
| **End-to-End Workflow** | Data → Model → Dashboard → Deployment |

---

## 🔗 Related Repositories

| Repository | Description |
|-------------|-------------|
| [Part I Repository](https://github.com/LaibaJawaid/Data-Science-and-Machine-Learning-Internship) | Initial tasks focusing on supervised ML models |
| [Part II Repository](https://github.com/LaibaJawaid/DataScience-Internship-Tasks-Part-II) | Advanced tasks focusing on unsupervised learning, forecasting, and dashboard development |

---

## How to Use

### Clone this Repository
```bash
git clone https://github.com/LaibaJawaid/Developers-Hub-Internship-Tasks.git
