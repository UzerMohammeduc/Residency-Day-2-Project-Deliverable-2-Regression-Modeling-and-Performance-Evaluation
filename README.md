# Residency-Day-2-Project-Deliverable-2-Regression-Modeling-and-Performance-Evaluation
# Deliverable 2: Regression Modeling and Performance Evaluation

## Dataset Summary

The Wisconsin Breast Cancer dataset was used to develop regression models for predicting the **worst area** of breast tumors. The dataset contains 569 observations and 32 variables describing characteristics extracted from digitized images of breast cell nuclei. The features include measurements such as mean radius, texture, perimeter, area, smoothness, compactness, concavity, symmetry, and corresponding worst-case values. Before modeling, the non-numeric **diagnosis** column was removed, while the **diagnosis_code** variable remained available as a numeric feature. Feature engineering was performed by creating three additional variables: **Area_Radius_Ratio**, **Texture_Perimeter**, and **Compactness_Concavity**, to capture additional relationships among the existing measurements and improve predictive performance.

## Modeling Process

The dataset was divided into training (80%) and testing (20%) subsets using a random train-test split. Two regression models were developed to predict the target variable, **worst area**. The first model was **Multiple Linear Regression**, which models the linear relationship between the target and predictor variables. The second model was **Ridge Regression**, a regularized regression technique that reduces model complexity by applying an L2 penalty to the regression coefficients. Model performance was evaluated using **R-squared (R²)**, **Mean Squared Error (MSE)**, and **Root Mean Squared Error (RMSE)**. Additionally, **10-fold cross-validation** was performed to evaluate each model's ability to generalize to unseen data.

## Evaluation Results

The Multiple Linear Regression model produced the best overall performance with an **R² of 0.9967**, **MSE of 1087.81**, and **RMSE of 32.98**. Ridge Regression also performed well, achieving an **R² of 0.9950**, **MSE of 1665.13**, and **RMSE of 40.81**. Cross-validation further confirmed the stability of both models, with average R² scores of **0.9957** for Multiple Linear Regression and **0.9939** for Ridge Regression. Based on these evaluation metrics, Multiple Linear Regression demonstrated the highest predictive accuracy and the lowest prediction error.

## Key Insights

The regression models achieved excellent predictive performance, indicating that the selected features effectively explained the variation in the target variable. The engineered features contributed positively to model accuracy by introducing additional relationships among the predictor variables. Although Ridge Regression is designed to reduce overfitting through regularization, it did not outperform Multiple Linear Regression because the dataset already exhibited strong linear relationships with limited overfitting. The high cross-validation scores demonstrated that both models generalized well to unseen data, while Multiple Linear Regression provided the most accurate and reliable predictions.

## Challenges and Solutions

Several challenges were encountered during model development. The dataset contained a categorical **diagnosis** column that was incompatible with regression algorithms, so it was removed before training. Another challenge involved improving predictive performance, which was addressed by creating engineered features that captured interactions between important variables. Finally, to ensure the models were not overfitting the training data, **10-fold cross-validation** was implemented. This provided a reliable estimate of model performance on unseen data and confirmed that the selected regression models generalized effectively.
