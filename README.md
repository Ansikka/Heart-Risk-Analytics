# ❤️ Heart Risk Analytics

A Machine Learning project that predicts the likelihood of heart disease using patient clinical data.
This project performs Exploratory Data Analysis (EDA), feature engineering, data preprocessing, and classification
using machine learning algorithms to assist in early heart disease risk prediction.

---

## 📌 Project Overview

Heart disease is one of the leading causes of death worldwide. Early prediction of cardiovascular disease can help healthcare professionals make timely decisions and improve patient outcomes.

This project uses the **UCI Heart Disease Dataset** (sourced from Kaggle) to analyze patient health records and build predictive machine learning models capable of classifying whether a patient is at risk of heart disease.

The project includes:

- Data exploration and visualization
- Correlation analysis
- Feature preprocessing
- One-Hot Encoding
- Feature Scaling
- Machine Learning model development
- Cross-validation for performance evaluation

---

## 🎯 Project Objective

The primary objective of this project is to:

- Analyze heart disease patient data.
- Identify relationships between clinical features.
- Build machine learning models for heart disease prediction.
- Compare different algorithms to determine the best-performing model.

---

## 📂 Dataset

**Dataset Source**

- UCI Heart Disease Dataset
- Kaggle: https://www.kaggle.com/ronitf/heart-disease-uci

### Dataset Description

The dataset contains patient medical information collected from multiple hospitals.

Each row represents one patient.

The target variable indicates:

- **0 → No Heart Disease**
- **1 → Heart Disease Present**

---

## 📊 Dataset Features

| Feature | Description |
|----------|-------------|
| age | Age of the patient |
| sex | Gender |
| cp | Chest Pain Type |
| trestbps | Resting Blood Pressure |
| chol | Serum Cholesterol |
| fbs | Fasting Blood Sugar |
| restecg | Resting ECG Results |
| thalach | Maximum Heart Rate Achieved |
| exang | Exercise Induced Angina |
| oldpeak | ST Depression |
| slope | Slope of Peak Exercise ST Segment |
| ca | Number of Major Vessels |
| thal | Thalassemia |
| target | Heart Disease (0/1) |

---

# 🛠️ Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn

---

# 📈 Project Workflow

## 1. Data Collection

- Imported the Heart Disease dataset from Kaggle.
- Loaded the dataset using Pandas.

---

## 2. Data Understanding

Performed:

- Dataset inspection
- Data types checking
- Statistical summary
- Missing value inspection

Functions used:

```python
df.info()
df.describe()
```

---

## 3. Exploratory Data Analysis (EDA)

Performed detailed analysis using:

### Histograms

To understand the distribution of numerical features.

### Count Plot

Checked the balance of target classes.

### Correlation Heatmap

Analyzed relationships between variables using Pearson correlation.

Visualizations included:

- Histograms
- Countplots
- Heatmaps

---

## 4. Feature Engineering

Categorical variables were converted into numerical format using:

- One-Hot Encoding

Columns encoded:

- sex
- cp
- fbs
- restecg
- exang
- slope
- ca
- thal

---

## 5. Data Preprocessing

Numerical features were standardized using:

- StandardScaler

Scaled features include:

- age
- trestbps
- chol
- thalach
- oldpeak

This improves model performance by bringing features onto a similar scale.

---

## 6. Train-Test Preparation

Separated:

- Features (X)
- Target (y)

Prepared data for machine learning model training.

---

# 🤖 Machine Learning Models

Two classification algorithms were implemented.

---

## 1️⃣ K-Nearest Neighbors (KNN)

The model was evaluated for multiple values of K.

- K values tested: 1–20
- Performance evaluated using 10-fold Cross Validation

The optimal value of K was selected based on the highest validation accuracy.

---

## 2️⃣ Random Forest Classifier

A Random Forest model was trained and evaluated using:

- Multiple Decision Trees
- Ensemble Learning
- 10-Fold Cross Validation

Random Forest helps reduce overfitting while improving prediction performance.

---

# 📏 Model Evaluation

The models were evaluated using:

- Cross Validation
- Accuracy Score

Validation Technique:

- **10-Fold Cross Validation**

This provides a more reliable estimate of model performance compared to a single train-test split.

---

# 📊 Data Visualizations

The project includes several visualizations such as:

- Distribution Histograms
- Correlation Heatmap
- Target Variable Count Plot
- KNN Accuracy vs Number of Neighbors

These visualizations help in understanding feature distributions and selecting the optimal model parameters.

---

# 🔍 Key Insights

- The dataset is relatively balanced between heart disease and non-heart disease cases.
- Certain clinical variables show stronger correlations with the target variable.
- Feature scaling significantly improves KNN performance.
- One-Hot Encoding effectively converts categorical variables into machine-learning-compatible format.
- Cross-validation provides a robust estimate of model performance.

---

# 📁 Project Structure

```
Heart-Risk-Analytics/
│
├── Heart Disease Predictions.ipynb
├── dataset.csv
├── README.md
└── images/
    ├── heatmap.png
    ├── histogram.png
    ├── countplot.png
    └── knn_accuracy.png
```

---

# 🚀 How to Run

### Clone Repository

```bash
git clone https://github.com/Ansikka/Heart-Risk-Analytics.git
```

### Navigate to Project

```bash
cd Heart-Risk-Analytics
```

### Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Heart Disease Predictions.ipynb
```

Run all cells to reproduce the analysis and model results.

---

# 📚 Python Libraries

```python
numpy
pandas
matplotlib
seaborn
scikit-learn
```

---

# 💡 Future Improvements

- Implement Logistic Regression
- Support Vector Machine (SVM)
- XGBoost Classifier
- Hyperparameter Tuning using GridSearchCV
- Feature Importance Analysis
- ROC Curve & AUC Score
- Precision, Recall & F1-Score
- Deploy the model using Streamlit or Flask
- Dockerize the application
- Integrate real-time patient data for predictions

---

# 📖 Learning Outcomes

Through this project, I gained practical experience in:

- Exploratory Data Analysis (EDA)
- Data Cleaning & Preprocessing
- Feature Engineering
- Data Visualization
- Feature Scaling
- One-Hot Encoding
- Machine Learning Classification
- Model Evaluation using Cross Validation
- Building reproducible machine learning workflows

---

# 👩‍💻 Author

**Anshika Sharma**

Biomedical Engineering Undergraduate | Data Analytics & Machine Learning Enthusiast

GitHub: https://github.com/Ansikka

---

## ⭐ If you found this project useful, consider giving it a Star!
