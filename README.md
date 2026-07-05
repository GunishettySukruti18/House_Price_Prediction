House Price Prediction using Linear Regression

##  Project Overview

This project predicts house prices using **Machine Learning (Linear Regression)**. It demonstrates the complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), model training, evaluation, and prediction.

The model is trained on the **House_price_prediction_Dataset** and predicts house prices based on several features such as average area income, house age, number of rooms, number of bedrooms, and area population.

---

##  Problem Statement

The objective of this project is to build a regression model that can accurately predict house prices using housing-related features.

---

##  Dataset

**Dataset Name:** House_price_prediction_Dataset

### Features

- Avg. Area Income
- Avg. Area House Age
- Avg. Area Number of Rooms
- Avg. Area Number of Bedrooms
- Area Population

### Target Variable

- Price

---

##  Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

##  Machine Learning Concepts Covered

- Supervised Learning
- Regression
- Linear Regression
- Exploratory Data Analysis (EDA)
- Feature Selection
- Correlation Analysis
- Train-Test Split
- Model Training
- Model Evaluation
- Model Prediction
- Model Saving

---

##  Exploratory Data Analysis

The following visualizations were created:

- Dataset Overview
- Dataset Information
- Histograms
- Correlation Heatmap
- Income vs Price Scatter Plot
- Actual vs Predicted Plot
- Residual Plot

---

##  Project Screenshots

### Dataset Preview

![](images/01_dataset_preview.png)

---

### Dataset Information

![](images/02_dataset_info.png)

---

### Feature Distribution

![](images/03_histograms.png)

---

### Correlation Heatmap

![](images/04_correlation_heatmap.png)

---

### Income vs Price

![](images/05_income_vs_price.png)

---

### Actual vs Predicted

![](images/06_actual_vs_predicted.png)

---

### Residual Plot

![](images/07_residual_plot.png)

---

### Model Performance

![](images/08_model_results.png)

---

### Sample Prediction

![](images/09_sample_prediction.png)

---

##  Model Performance

| Metric | Value |
|---------|-------|
| Mean Absolute Error (MAE) | 80,879.10 |
| Mean Squared Error (MSE) | 10,089,009,299.50 |
| Root Mean Squared Error (RMSE) | 100,444.06 |
| R² Score | **0.9180** |

---

##  Results

- Successfully trained a Linear Regression model.
- Achieved an **R² Score of 0.918**, indicating that the model explains approximately **91.8% of the variance** in house prices.
- Generated predictions for unseen data.
- Saved the trained model using Joblib.

---

##  How to Run

1. Clone the repository

```bash
git clone <your-repository-link>
```

2. Install the required libraries

```bash
pip install -r requirements.txt
```

3. Open the notebook

```
House_Price_Prediction.ipynb
```

4. Run all cells.

---

##  Project Structure

```
House-Price-Prediction/
│
├── House_Price_Prediction.ipynb
├── requirements.txt
├── README.md
│
├── dataset/
│     └── House_price_prediction_Dataset.csv
│
└── images/
      ├── 01_dataset_preview.png
      ├── 02_dataset_info.png
      ├── 03_histograms.png
      ├── 04_correlation_heatmap.png
      ├── 05_income_vs_price.png
      ├── 06_actual_vs_predicted.png
      ├── 07_residual_plot.png
      ├── 08_model_results.png
      └── 09_sample_prediction.png
```

---

##  Future Improvements

- Improve prediction accuracy using Random Forest Regression.
- Compare multiple regression algorithms.
- Deploy the model using Streamlit.
- Add user input through a web interface.

---

##  Author

**Sukruti Gunishetty**

B.Tech CSE (AI & ML)

Artificial Intelligence | Machine Learning | Data Analytics | Python | SQL | Power BI | Operating Systems

---

⭐ If you found this project useful, consider giving it a star.
