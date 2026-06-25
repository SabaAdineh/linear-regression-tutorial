# Linear Regression Methods

This project demonstrates various linear regression techniques and their implementations using Python, covering fundamental concepts from basic linear regression to advanced regularization methods.

## Overview

The notebook explores linear regression through multiple approaches:

- **Normal Equation** - Closed-form solution for linear regression
- **Scikit-learn Linear Regression** - Implementation using sklearn
- **Gradient Descent Variants**:
  - Batch Gradient Descent
  - Stochastic Gradient Descent (SGD)
- **Polynomial Regression** - Extending linear regression to polynomial features
- **Learning Curves** - Model evaluation and overfitting detection
- **Regularization Techniques**:
  - Ridge Regression (L2 regularization)
  - Lasso Regression (L1 regularization)
  - Elastic Net (Combination of L1 and L2)

## Visualizations

The notebook includes visualizations for:
- Data point distribution
- Regression line fittings
- Learning curves for model evaluation
- Polynomial regression with different degrees

## Requirements

Install the required packages:
```bash
pip install -r requirements.txt
```

## Usage

Open the Jupyter notebook:
```bash
jupyter notebook linearRegression.ipynb
```

## Key Features

- **Normal Equation Implementation**: Direct mathematical solution for optimal parameters
- **Gradient Descent**: Step-by-step implementation of batch and stochastic gradient descent
- **Polynomial Features**: Transform input features to capture non-linear relationships
- **Learning Curves**: Visual validation of model performance and overfitting
- **Regularization**: Implementation of ridge, lasso, and elastic net regularization

## Technical Details

- Uses NumPy for numerical computations
- Matplotlib for data visualization
- Scikit-learn for machine learning implementations
- Comprehensive coverage from basic to advanced regression techniques

## Results

The notebook demonstrates how different regression techniques perform on the same dataset, highlighting the trade-offs between model complexity, overfitting, and generalization performance.
