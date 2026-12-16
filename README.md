# ML-practice
# Linear Regression – Machine Learning Practice 🚀

## 📌 About This Practice

This repository contains my hands-on practice of Machine Learning using **Linear Regression**. The objective was to understand the complete machine learning workflow, from data exploration and preprocessing to model training, evaluation, and prediction.

I followed a step-by-step approach to understand how raw data is transformed into a predictive model.

## 🔄 Machine Learning Workflow

### 1. Exploratory Data Analysis (EDA)
- Understanding the dataset structure.
- Checking rows, columns, and data types.
- Identifying missing values.
- Analyzing statistical summaries.
- Exploring relationships between variables using visualizations.

### 2. Outlier Detection
- Detecting outliers using the IQR method.
- Visualizing outliers using boxplots.
- Analyzing and handling outliers where necessary.

### 3. Data Preprocessing
- Handling missing values.
- Removing unnecessary columns, if required.
- Preparing the dataset for model building.

### 4. Encoding
- Identifying categorical features.
- Converting categorical variables into numerical format.
- Applying appropriate encoding techniques.

### 5. Train-Test Split
- Separating independent and dependent variables.
- Splitting the dataset into training and testing sets.
- Preparing data for model training and evaluation.

### 6. Model Selection
- Understanding different regression algorithms.
- Selecting **Linear Regression** for this practice.
- Understanding the relationship between independent and dependent variables.

### 7. Model Training
- Importing Linear Regression from Scikit-learn.
- Training the model using training data.
- Fitting the model to identify the best-fit line.

### 8. Model Evaluation
Evaluating model performance using different evaluation metrics.

**Metrics Used:**
- Mean Squared Error (MSE)
- Mean Absolute Error (MAE)
- R-squared (R²) Score

### 9. Prediction
- Making predictions using testing data.
- Comparing actual values with predicted values.
- Predicting values using the training dataset.
- Comparing training and testing R² scores.

## 📊 Model Performance

### Evaluation Results

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 332.94 |
| Test R² Score | 0.5476 |
| Training R² Score | 0.5535 |

**Note:** The MAE value represents the average absolute difference between actual and predicted values. MSE was also included in the evaluation code, but its numerical output was not recorded here.

### Training vs Testing Performance

- Training R² Score: 55.35%
- Testing R² Score: 54.76%

The training and testing scores are quite close, indicating similar performance on both datasets. However, the R² scores suggest that the model explains approximately 55% of the variation in the target variable.

## 🛠️ Technologies & Libraries Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 📂 Repository Structure

```text
Machine-Learning/
│
├── README.md
└── Machine_Learning_Practice.ipynb
```

## 🎯 Learning Outcomes

Through this practice, I gained hands-on experience with:

- Performing EDA and data preprocessing.
- Detecting and handling outliers.
- Encoding categorical variables.
- Splitting datasets into training and testing sets.
- Selecting and training a Linear Regression model.
- Evaluating model performance using regression metrics.
- Making predictions on unseen data.
- Comparing training and testing performance.

## 🚀 Conclusion

This practice helped me understand the complete workflow of building a Machine Learning model using Linear Regression.

It strengthened my practical understanding of data preprocessing, model training, evaluation metrics, and prediction.

This is an important step in my continuous learning journey in Machine Learning. I look forward to exploring more algorithms and working on real-world datasets.

**Learning by doing. Improving through practice.** 🚀

#MachineLearning #LinearRegression #Python #ScikitLearn #DataScience #LearningJourney
