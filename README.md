# Video Game Sales Prediction

## Project Overview

This project explores the application of machine learning and deep learning to predict global video game sales based on historical data and video game characteristics.

The objective is to identify factors associated with commercial success and compare the predictive performance of traditional machine learning and artificial neural networks.

## Business Objective

Video game publishers invest significant resources into development, marketing, and distribution. Predicting video game sales could help businesses make more informed decisions regarding development budgets, marketing strategies, platform selection, and resource allocation.

## Dataset

The project uses the Video Game Sales 2024 dataset, collected from VGChartz and obtained through Kaggle.

- Original records: 64,016
- Original features and columns: 14
- Usable records after cleaning: 18,922
- Target variable: Total global sales (millions of units)
- Dataset type: Structured numerical and categorical data

Dataset source: https://www.kaggle.com/datasets/asaniczka/video-game-sales-2024

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow
- Keras
- Jupyter Notebook

## Methodology

### Exploratory Data Analysis

- Descriptive statistics
- Missing value and duplicate handling
- Data visualization
- Correlation analysis
- Outlier identification

### Data Preprocessing

- One-hot encoding
- Numerical feature standardization
- Missing value imputation
- Release year and month extraction
- Grouped training, validation, and testing splits
- Data leakage prevention

### Machine Learning

A Random Forest Regression model was developed to predict global video game sales using video game characteristics.

### Deep Learning

An Artificial Neural Network was developed using TensorFlow and Keras. The architecture includes three hidden layers, ReLU activation functions, dropout regularization, and a linear output layer. Early stopping was implemented to reduce overfitting.

### Hyperparameter Optimization

RandomizedSearchCV was used to optimize the Random Forest model by evaluating 15 hyperparameter combinations through three-fold grouped cross-validation.

## Model Performance

| Model | MAE | MSE | RMSE | R-squared |
| Random Forest | 0.3418 | 0.6070 | 0.7791 | 0.2952 |
| Artificial Neural Network | 0.3115 | 0.5283 | 0.7269 | 0.3866 |
| Optimized Random Forest | 0.3105 | 0.5349 | 0.7314 | 0.3789 |

## Key Findings

- Global video game sales follow a heavily right-skewed distribution.
- Sports games generated the highest recorded cumulative sales by genre.
- PlayStation 2 generated the highest recorded cumulative sales among gaming platforms.
- Critic scores demonstrated a weak positive correlation with global sales.
- The Artificial Neural Network achieved the highest R-squared value and lowest RMSE.
- The optimized Random Forest achieved the lowest MAE.
- Hyperparameter tuning improved Random Forest performance across all four evaluation metrics.

## Limitations

Approximately 70.44% of the original dataset contained missing target values. Additionally, the models struggled to accurately predict exceptionally successful video games.

The evaluation measures generalization to unseen game titles rather than strictly forecasting future releases. Additional features such as marketing budgets, development costs, franchise popularity, and consumer demand could potentially improve predictive performance.

## Conclusion

The results demonstrate that machine learning and deep learning can identify patterns associated with video game sales. Although predictive accuracy remains limited, these techniques could support data-driven business decisions in the video game industry.
