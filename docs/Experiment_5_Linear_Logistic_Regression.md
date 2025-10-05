# Experiment 5: Linear and Logistic Regression

**Date:** October 5, 2025

---

## 1. AIM

To implement and evaluate Linear Regression on the Housing Dataset for price prediction and Logistic Regression on the Breast Cancer Dataset for binary classification, demonstrating supervised machine learning techniques.

---

## 2. SOFTWARE REQUIREMENTS

### Hardware Requirements:
- Processor: Intel Core i3 or higher
- RAM: 4 GB or more (8 GB recommended)
- Storage: 1 GB free space

### Software Requirements:
- **Operating System:** Windows 10/11, macOS, or Linux
- **Python:** Version 3.8 or higher
- **Jupyter Notebook:** Version 6.0 or higher
- **IDE:** VS Code, Anaconda Navigator, or Google Colab

### Python Libraries:
- **Pandas:** Version 1.3 or higher - For data manipulation
- **NumPy:** Version 1.21 or higher - For numerical operations
- **Matplotlib:** Version 3.4 or higher - For visualization
- **Seaborn:** Version 0.11 or higher - For statistical plots
- **Scikit-learn:** Version 0.24 or higher - For machine learning algorithms

### Datasets:
- **Housing Dataset:** Contains features related to housing properties for price prediction
- **Breast Cancer Dataset:** Contains features from cell nuclei for malignancy classification

### Installation Command:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 3. THEORY

### 3.1 Introduction to Regression

Regression analysis is a supervised machine learning technique used to model and analyze the relationship between a dependent variable (target) and one or more independent variables (features). Regression helps in prediction, forecasting, and understanding variable relationships.

**Types of Regression:**
- Linear Regression (continuous output)
- Logistic Regression (categorical output)
- Polynomial Regression
- Ridge and Lasso Regression
- Support Vector Regression

### 3.2 Linear Regression

#### **3.2.1 Concept and Mathematical Foundation**

Linear Regression models the relationship between independent variables (X) and a dependent variable (y) by fitting a linear equation.

**Simple Linear Regression:**
```
y = β₀ + β₁x + ε
```

**Multiple Linear Regression:**
```
y = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ + ε
```

Where:
- y: Dependent variable (target)
- x₁, x₂, ..., xₙ: Independent variables (features)
- β₀: Intercept (bias term)
- β₁, β₂, ..., βₙ: Coefficients (weights)
- ε: Error term (residuals)

#### **3.2.2 Assumptions of Linear Regression**

**Linearity:**
- Relationship between X and y is linear
- Can be verified using scatter plots

**Independence:**
- Observations are independent of each other
- No autocorrelation in residuals

**Homoscedasticity:**
- Constant variance of residuals
- Error terms have uniform variance across all values

**Normality:**
- Residuals follow normal distribution
- Can be checked using Q-Q plots or histograms

**No Multicollinearity:**
- Independent variables are not highly correlated
- Checked using correlation matrix or VIF

#### **3.2.3 Cost Function**

Linear Regression uses Mean Squared Error (MSE) as the cost function:

```
MSE = (1/n) Σ(yᵢ - ŷᵢ)²
```

Where:
- n: Number of samples
- yᵢ: Actual value
- ŷᵢ: Predicted value

#### **3.2.4 Optimization Method**

**Ordinary Least Squares (OLS):**
- Minimizes sum of squared residuals
- Analytical solution available
- Most common method

**Gradient Descent:**
- Iterative optimization
- Updates parameters to minimize cost
- Used for large datasets

**Normal Equation:**
```
β = (XᵀX)⁻¹Xᵀy
```

Provides closed-form solution for optimal coefficients.

#### **3.2.5 Evaluation Metrics**

**R² Score (Coefficient of Determination):**
- Measures proportion of variance explained
- Range: 0 to 1 (higher is better)
- R² = 1 - (SS_res / SS_tot)

**Mean Squared Error (MSE):**
- Average of squared differences
- Sensitive to outliers
- Lower is better

**Root Mean Squared Error (RMSE):**
- Square root of MSE
- Same unit as target variable
- Lower is better

**Mean Absolute Error (MAE):**
- Average of absolute differences
- Less sensitive to outliers
- Lower is better

### 3.3 Logistic Regression

#### **3.3.1 Concept and Mathematical Foundation**

Logistic Regression is used for binary classification problems. Despite its name, it's a classification algorithm that predicts the probability of an instance belonging to a particular class.

**Logistic Function (Sigmoid):**
```
σ(z) = 1 / (1 + e⁻ᶻ)
```

Where z = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ

**Properties:**
- Output range: (0, 1)
- Interpreted as probability
- S-shaped curve
- Decision boundary at 0.5

**Decision Rule:**
- If σ(z) ≥ 0.5, predict class 1
- If σ(z) < 0.5, predict class 0

#### **3.3.2 Odds and Log-Odds**

**Odds:**
```
Odds = P(y=1) / P(y=0) = P(y=1) / (1 - P(y=1))
```

**Log-Odds (Logit):**
```
logit(p) = ln(Odds) = β₀ + β₁x₁ + β₂x₂ + ... + βₙxₙ
```

The linear combination of features represents log-odds.

#### **3.3.3 Cost Function**

Logistic Regression uses Binary Cross-Entropy (Log Loss):

```
Cost = -(1/n) Σ[yᵢ log(ŷᵢ) + (1-yᵢ) log(1-ŷᵢ)]
```

**Properties:**
- Penalizes confident wrong predictions heavily
- Convex function (has global minimum)
- Suitable for gradient descent

#### **3.3.4 Optimization**

**Gradient Descent:**
- Iterative parameter updates
- Learning rate controls step size
- Converges to global minimum

**Other Optimizers:**
- Stochastic Gradient Descent (SGD)
- Adam optimizer
- L-BFGS for small datasets

#### **3.3.5 Evaluation Metrics**

**Confusion Matrix:**
```
                Predicted
                 0    1
Actual    0     TN   FP
          1     FN   TP
```

Where:
- TP (True Positive): Correctly predicted positive
- TN (True Negative): Correctly predicted negative
- FP (False Positive): Incorrectly predicted positive (Type I error)
- FN (False Negative): Incorrectly predicted negative (Type II error)

**Accuracy:**
```
Accuracy = (TP + TN) / (TP + TN + FP + FN)
```
- Overall correctness
- Can be misleading with imbalanced classes

**Precision:**
```
Precision = TP / (TP + FP)
```
- Of all positive predictions, how many were correct
- Important when false positives are costly

**Recall (Sensitivity, True Positive Rate):**
```
Recall = TP / (TP + FN)
```
- Of all actual positives, how many were identified
- Important when false negatives are costly

**F1-Score:**
```
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```
- Harmonic mean of precision and recall
- Balances both metrics

**ROC-AUC (Receiver Operating Characteristic - Area Under Curve):**
- Plots True Positive Rate vs False Positive Rate
- AUC ranges from 0 to 1
- Higher AUC indicates better classification
- Threshold-independent metric

**Specificity (True Negative Rate):**
```
Specificity = TN / (TN + FP)
```
- Of all actual negatives, how many were identified

### 3.4 Feature Scaling

#### **3.4.1 Importance**

Feature scaling ensures all features contribute equally to model training:
- Prevents features with larger scales from dominating
- Speeds up gradient descent convergence
- Improves model performance
- Essential for distance-based algorithms

#### **3.4.2 Standardization (Z-score Normalization)**

```
x_scaled = (x - μ) / σ
```

Where:
- μ: Mean of feature
- σ: Standard deviation

**Properties:**
- Transforms to mean=0, std=1
- Preserves outliers
- Preferred for logistic regression

#### **3.4.3 Min-Max Normalization**

```
x_scaled = (x - x_min) / (x_max - x_min)
```

**Properties:**
- Scales to range [0, 1]
- Sensitive to outliers
- Preserves zero entries

### 3.5 Train-Test Split

#### **3.5.1 Purpose**

- Evaluate model on unseen data
- Prevent overfitting
- Assess generalization ability
- Validate model performance

#### **3.5.2 Common Split Ratios**

- 80-20 split: 80% training, 20% testing
- 70-30 split: 70% training, 30% testing
- 60-40 split: For smaller datasets

#### **3.5.3 Stratified Splitting**

- Maintains class distribution in both sets
- Important for imbalanced datasets
- Ensures representative samples

### 3.6 Overfitting and Underfitting

#### **3.6.1 Overfitting**

**Characteristics:**
- High training accuracy, low test accuracy
- Model learns noise and details
- Poor generalization

**Solutions:**
- Regularization (L1, L2)
- Increase training data
- Feature selection
- Cross-validation
- Early stopping

#### **3.6.2 Underfitting**

**Characteristics:**
- Low training and test accuracy
- Model too simple
- Fails to capture patterns

**Solutions:**
- Increase model complexity
- Add more features
- Reduce regularization
- Train longer

### 3.7 Regularization

#### **3.7.1 L1 Regularization (Lasso)**

```
Cost = MSE + λΣ|βᵢ|
```

- Adds absolute value of coefficients
- Can drive coefficients to zero
- Performs feature selection

#### **3.7.2 L2 Regularization (Ridge)**

```
Cost = MSE + λΣβᵢ²
```

- Adds squared coefficients
- Shrinks coefficients towards zero
- Handles multicollinearity

### 3.8 Use Cases

#### **3.8.1 Linear Regression Applications**

- House price prediction
- Sales forecasting
- Stock price prediction
- Weather forecasting
- Risk assessment
- Trend analysis

#### **3.8.2 Logistic Regression Applications**

- Medical diagnosis (disease detection)
- Email spam detection
- Credit approval
- Customer churn prediction
- Fraud detection
- Marketing response prediction

---

## 4. CONCLUSION

This experiment successfully implemented and evaluated both Linear Regression and Logistic Regression algorithms on real-world datasets.

### Key Learnings:

**Linear Regression (Housing Dataset):**
- Successfully predicted house prices using multiple features
- Achieved reasonable R² score indicating good model fit
- Identified key factors influencing housing prices (e.g., location, size, amenities)
- Evaluated model using MSE, RMSE, MAE, and R²
- Visualized actual vs predicted values and residual plots
- Feature coefficients revealed relative importance of each variable

**Logistic Regression (Breast Cancer Dataset):**
- Accurately classified tumors as malignant or benign
- Achieved high accuracy, precision, and recall metrics
- Generated confusion matrix showing prediction distribution
- ROC-AUC curve demonstrated strong classification performance
- Feature importance helped identify critical diagnostic features
- Proper scaling improved model convergence and performance

### Technical Skills Developed:

1. **Data Preprocessing:**
   - Handling missing values
   - Feature scaling and normalization
   - Train-test split implementation
   - Data exploration and visualization

2. **Model Building:**
   - Linear Regression implementation
   - Logistic Regression implementation
   - Parameter tuning
   - Model training and prediction

3. **Model Evaluation:**
   - Regression metrics (R², MSE, RMSE, MAE)
   - Classification metrics (Accuracy, Precision, Recall, F1, AUC)
   - Confusion matrix interpretation
   - ROC curve analysis

4. **Visualization:**
   - Actual vs predicted plots
   - Residual analysis
   - Feature importance charts
   - ROC curves
   - Confusion matrix heatmaps

### Comparison of Algorithms:

| Aspect | Linear Regression | Logistic Regression |
|--------|------------------|---------------------|
| Output | Continuous values | Probability (0-1) |
| Use Case | Prediction | Classification |
| Cost Function | MSE | Log Loss |
| Assumptions | Linearity, normality | Independence |
| Evaluation | R², MSE, RMSE | Accuracy, Precision, Recall |
| Decision Boundary | N/A | Linear or non-linear |

### Best Practices Implemented:

1. Always split data before any preprocessing
2. Scale features for better convergence
3. Use stratified splitting for imbalanced classes
4. Evaluate multiple metrics, not just accuracy
5. Visualize results for better interpretation
6. Check for overfitting using train-test comparison
7. Analyze feature importance for insights
8. Validate assumptions before model application

### Practical Applications:

**Business:**
- Pricing strategies based on market factors
- Customer behavior prediction
- Risk assessment and mitigation
- Resource allocation optimization

**Healthcare:**
- Disease diagnosis and prognosis
- Treatment effectiveness prediction
- Patient risk stratification
- Medical image classification

**Finance:**
- Credit scoring
- Fraud detection
- Stock market prediction
- Loan default prediction

**Marketing:**
- Customer churn prediction
- Campaign response modeling
- Lead scoring
- Customer lifetime value prediction

### Limitations and Considerations:

**Linear Regression:**
- Assumes linear relationships
- Sensitive to outliers
- Requires normally distributed residuals
- Cannot handle categorical targets

**Logistic Regression:**
- Assumes linear decision boundary
- May underfit complex patterns
- Sensitive to feature scaling
- Requires large sample size

### Future Enhancements:

1. **Polynomial Regression:** Capture non-linear relationships
2. **Regularization:** Implement Ridge/Lasso to prevent overfitting
3. **Feature Engineering:** Create interaction terms and transformations
4. **Cross-Validation:** Use k-fold CV for robust evaluation
5. **Ensemble Methods:** Combine with other algorithms
6. **Hyperparameter Tuning:** Optimize model parameters
7. **Advanced Algorithms:** Try Random Forest, XGBoost, Neural Networks

Both Linear and Logistic Regression serve as fundamental algorithms in machine learning, providing interpretable results and serving as baselines for more complex models. Understanding these algorithms is essential for any data scientist or machine learning practitioner.

---

**Signature:**

Student Name: ___________________

Roll No: ___________________

Date: ___________________

Faculty Signature: ___________________
