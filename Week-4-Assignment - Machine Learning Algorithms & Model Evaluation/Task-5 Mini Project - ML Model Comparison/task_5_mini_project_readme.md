# Car Price Prediction – Machine Learning Model Comparison

## 1. Project Information
- **Student Name:** Nune Venkata Yasasvi
- **Assignment:** Week-4 Task-5
- **Project Title:** Machine Learning Model Comparison
- **Project Domain:** Machine Learning – Regression
- **Marks:** 20

## 2. About the Project
This project focuses on predicting used car selling prices using Machine Learning techniques. Two regression algorithms are developed, trained, tested, and compared to identify the better-performing model.

## 3. Dataset Information
- **Dataset File:** `car_price_dataset.csv`
- **Number of Records:** 30
- **Input Features:**
  - `Year`
  - `Present_Price`
  - `Kms_Driven`
  - `Fuel_Type`
- **Target Variable:** `Selling_Price`

## 4. Algorithms Implemented
### Model 1: Linear Regression
- Identifies linear relationships between input features and selling prices.
- Predicts car prices using the learned relationship.

### Model 2: Decision Tree Regressor
- Learns decision rules from the training dataset.
- Predicts selling prices based on feature values.

## 5. Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 6. Implementation Steps
1. Import required libraries.
2. Load the car price dataset.
3. Explore dataset information.
4. Clean and preprocess the data.
5. Handle missing values and duplicates.
6. Select input features and target variable.
7. Apply One-Hot Encoding.
8. Split the dataset into training and testing sets.
9. Train Linear Regression.
10. Train Decision Tree Regressor.
11. Generate predictions.
12. Evaluate both models.
13. Compare model performance.
14. Generate visualizations.

## 7. Model Evaluation
The following metrics are used:
- **MAE** – Mean Absolute Error
- **MSE** – Mean Squared Error
- **RMSE** – Root Mean Squared Error
- **R² Score** – Coefficient of Determination

The model comparison is based on the actual evaluation results.

## 8. Visualization Outputs
Three visualizations are generated:
1. Actual vs Predicted Car Prices
2. Model Performance Comparison
3. Prediction Error Comparison

## 9. Project Files
### Dataset Files
- `car_price_dataset.csv` – Original dataset
- `car_price_cleaned.csv` – Cleaned dataset

### Jupyter Notebook
- `Task-5-Mini Project - ML Model Comparison.ipynb` – Complete project code and execution.

### Visualization Files
- `actual_vs_predicted.png` – Actual and predicted price visualization
- `model_comparison.png` – Model performance visualization
- `prediction_error.png` – Prediction error visualization

### Report and README Files
- `Task-5-Mini Project - ML Model Comparison Report.pdf` – Final project report.
- `Task-5-Mini Project - ML Model Comparison README.pdf` – README documentation in PDF format.
- `task_5_mini_project_readme.md` – Project README Markdown file.

### Screenshot Folder
- `Screenshot Outputs/` – Execution screenshots of dataset loading, data cleaning, feature selection, model training, evaluation, and visualizations.

## 10. How to Execute the Project
1. Install Python and the required libraries.
2. Open Jupyter Notebook.
3. Open the project notebook.
4. Place the original CSV dataset in the notebook folder.
5. Execute all notebook cells in sequence.
6. Review model predictions and evaluation results.
7. View the generated comparison graphs.

## 11. Expected Outcome
The project demonstrates how two regression algorithms can be used for car price prediction. Their performance is compared using evaluation metrics and visualizations to identify the more suitable model.

## 12. Conclusion
This project provides practical experience in data preprocessing, feature selection, regression model development, prediction, evaluation, and model comparison. It also demonstrates the importance of evaluating multiple Machine Learning algorithms before selecting a suitable model.

**Project Status:** Prepared for execution and submission.