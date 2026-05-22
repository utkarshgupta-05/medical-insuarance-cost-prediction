# Medical Insurance Cost Prediction

A complete Machine Learning project that predicts individual medical insurance charges using demographic and health-related information.

This project explores feature engineering, data preprocessing, exploratory data analysis, and regression modeling using multiple machine learning algorithms.

---

## 📌 Project Overview

Healthcare insurance costs vary significantly depending on factors such as age, BMI, smoking habits, and region.

The goal of this project is to build and compare regression models capable of predicting insurance charges accurately.

The project includes:

- Data preprocessing pipeline
- Exploratory Data Analysis (EDA)
- Feature engineering
- Multiple regression models
- Model evaluation using standard regression metrics
- Visualization of model performance

---

## 🚀 Features

- Clean and structured machine learning workflow
- Data preprocessing using Scikit-learn Pipelines
- Comparison of multiple regression algorithms
- Feature combination experiments
- Data visualization and analysis
- Log transformation for skewed target distribution
- End-to-end implementation inside Jupyter Notebook

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook / Google Colab

---

## 📂 Dataset

The dataset used is the popular **Medical Insurance Cost Dataset** containing:

| Feature | Description |
|---|---|
| age | Age of the individual |
| sex | Gender |
| bmi | Body Mass Index |
| children | Number of dependents |
| smoker | Smoking status |
| region | Residential region |
| charges | Medical insurance cost (target variable) |

---

## 📊 Exploratory Data Analysis

The project performs various EDA techniques including:

- Distribution analysis of insurance charges
- Pairplot visualization
- Correlation analysis
- Missing value inspection
- Average insurance cost comparison by smoker status

### Key Insights

- Smokers have significantly higher medical charges.
- Age strongly influences insurance costs.
- BMI has moderate correlation with charges.
- Insurance charges are highly right-skewed.

---

## ⚙️ Data Preprocessing

The preprocessing pipeline includes:

### Numerical Features
- Median imputation
- Standard scaling

### Categorical Features
- Most frequent value imputation
- One-hot encoding

### Additional Processing
- Log transformation of target variable using `log1p()` to reduce skewness

---

## 🤖 Machine Learning Models

The following regression models were implemented and compared:

### 1. Linear Regression
A baseline regression model used for comparison.

### 2. Random Forest Regressor
An ensemble tree-based model capable of capturing non-linear relationships.

### 3. XGBoost Regressor
A gradient boosting algorithm optimized for performance and prediction accuracy.

---

## 🧪 Feature Combination Experiments

Different feature subsets were tested to analyze their impact on prediction performance:

- Age Only
- BMI Only
- Smoker Only
- Age + BMI
- BMI + Smoker
- Age + Smoker
- Age + BMI + Smoker
- All Features

This experimentation helped identify the most influential predictors.

---

## 📈 Evaluation Metrics

Models were evaluated using:

| Metric | Description |
|---|---|
| RMSE | Root Mean Squared Error |
| MAE | Mean Absolute Error |
| R² Score | Goodness of fit |

---

## 📉 Visualizations Included

- Charges distribution histogram
- Pairplot analysis
- Correlation heatmap
- Model comparison charts
- Actual vs Predicted scatter plots
- Feature combination vs R² score graphs

---

## 🏆 Final Results

The project observed that:

- Smoking status is the strongest predictor of insurance cost.
- Ensemble models outperform basic linear regression.
- XGBoost achieved the best overall performance.
- Log transformation improved prediction stability.

---

## 💻 Machine Learning Workflow

The complete machine learning workflow, preprocessing pipelines, feature engineering, training, and evaluation are implemented directly inside the notebook for easy reproducibility and experimentation.

---

## ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/medical-insurance-cost-prediction.git
```

### 2. Navigate to Project Directory

```bash
cd medical-insurance-cost-prediction
```

### 3. Install Required Libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost
```

### 4. Run the Notebook

Open the notebook using Jupyter Notebook or Google Colab and run all cells.

---

## 📁 Project Structure

```bash
medical-insurance-cost-prediction/
│
├── insurance.csv
├── Medic_insuarance_prediction.ipynb
└── README.md
```

---

## 📌 Future Improvements

- Hyperparameter tuning
- Cross-validation
- Streamlit/Flask deployment
- Docker containerization
- Feature importance visualization
- Model deployment using APIs

---

## 📚 Learning Outcomes

This project demonstrates practical understanding of:

- Regression problems
- Machine learning pipelines
- Data preprocessing
- Feature engineering
- Model evaluation
- Ensemble learning
- Data visualization

---

## 👨‍💻 Author

**Utkarsh Gupta**

If you found this project useful, feel free to ⭐ the repository.
