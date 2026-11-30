# Student Marks Prediction using Simple Linear Regression

## Overview
This project predicts student marks based on the number of hours studied using **Simple Linear Regression**. It demonstrates an end-to-end regression workflow, from data inspection and exploratory analysis to model training, prediction, and evaluation.

## Objective
- Explore the relationship between study hours and student marks.
- Train a Simple Linear Regression model.
- Predict marks from study hours.
- Evaluate the model using regression metrics and visualizations.

## Dataset
The dataset contains 262 observations and two columns:
URL = https://github.com/GirishKumarSahu/StudentVsMarks/blob/main/student_scores.csv

| Column | Description | Role |
|---|---|---|
| `Hours` | Number of hours studied | Feature (X) |
| `Scores` | Student marks | Target (y) |

The notebook checks the dataset for missing values and duplicate records. The dataset is loaded from its original source and is not included in this repository.

## Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Project Workflow
1. Import required libraries and load the dataset.
2. Inspect the data and perform data-quality checks.
3. Perform Exploratory Data Analysis (EDA).
4. Select the feature (`Hours`) and target (`Scores`).
5. Split the data into training and testing sets.
6. Train a Simple Linear Regression model.
7. Visualize the regression line.
8. Generate predictions.
9. Compare actual and predicted marks.
10. Analyze residuals and evaluate the model.

## Model
Simple Linear Regression models the relationship between one input feature and a numerical target.

**Equation:**

`y = mx + b`

Where:
- `y` = Predicted marks
- `x` = Study hours
- `m` = Slope (coefficient)
- `b` = Intercept

## Model Evaluation

The model was evaluated on the test dataset.

| Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 4.6534 |
| Mean Squared Error (MSE) | 45.7389 |
| Root Mean Squared Error (RMSE) | 6.7631 |
| R-squared (R²) | 0.9112 |

### Results
- The model achieved an R² score of approximately 0.9112.
- The Mean Absolute Error was approximately 4.65 marks.
- The model captured the overall linear relationship between study hours and marks.

R² is not classification accuracy. It indicates how much variation in the test-set scores the model explains relative to a mean-value baseline.

## Visualizations
The notebook includes:
- Study Hours vs Scores scatter plot
- Regression line visualization
- Residual plot
- Actual vs Predicted Marks plot

## Limitations
- The model uses only one feature: study hours.
- Student performance can depend on other factors that are not included.
- The dataset contains some unusual patterns, so results should be interpreted cautiously.
- Evaluation is based on a single train-test split. Performance may differ on other splits or independently collected data.

## Future Improvements
- Implement Simple Linear Regression manually using NumPy.
- Perform cross-validation.
- Investigate unusual data patterns and potential outliers.
- Explore additional relevant features.
- Compare Linear Regression with other regression algorithms.

## Repository Structure

```text
student-marks-prediction-linear-regression/
│
├── README.md
└── simple_linear_regression.ipynb
```

## How to Run
1. Open the notebook in Google Colab or Jupyter Notebook.
2. Load the dataset from its original source.
3. Run the notebook cells sequentially.

## Learning Outcomes
- Understand the Simple Linear Regression workflow.
- Perform data inspection and exploratory analysis.
- Train a regression model using Scikit-learn.
- Generate predictions on unseen data.
- Evaluate regression models using MAE, MSE, RMSE, and R².
- Interpret model performance using visualizations.

---

**Author:** Yashdeep Patil  
**Project Type:** Machine Learning — Regression  
**Status:** Completed
