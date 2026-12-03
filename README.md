# Pump Predictive Modeling ⚙️

## About the Project
This project is part of my **Internship**. It focuses on applying Machine Learning techniques to industrial pump data using Python and Scikit-learn.

The project uses two Machine Learning models to analyze pump performance and estimate potential faults.

## Project Tasks

### 1. Linear Regression
- Predict pump power based on flow rate.
- Calculate the model slope and intercept.
- Compare the model's prediction error with a simple average-based baseline.
- Test predictions at different flow values.

### 2. Logistic Regression
- Estimate pump fault probabilities based on vibration readings.
- Predict fault probabilities for different vibration values.
- Experiment with classification thresholds (0.3 and 0.5).
- Compare the number of flagged records at each threshold.

## Key Results
- Linear Regression achieved an average absolute error of approximately 0.56 kW.
- The baseline average prediction error was approximately 3.3 kW.
- At a flow rate of 55, the predicted power is approximately 12.0 kW.
- The estimated fault probabilities increase with vibration readings.

## Technologies & Libraries
- Python
- Pandas
- Scikit-learn
- Linear Regression
- Logistic Regression

## What I Learned
- Building Regression models.
- Building Classification models.
- Making predictions using trained models.
- Evaluating model errors.
- Understanding classification probabilities and thresholds.
- Comparing Machine Learning models with a baseline.

## Limitations
- Models were evaluated on the same 28 rows used for training.
- Testing on unseen data has not been performed yet.
- Predictions outside the original flow range are not reliable.
- Other models and additional features have not been explored yet.

## Project Status
Completed as part of my Internship Training.
