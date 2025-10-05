# Experiment 6: Decision Tree and K-Nearest Neighbors Classifiers

**Date:** October 5, 2025

---

## 1. AIM

To implement and evaluate Decision Tree Classifier and K-Nearest Neighbors (KNN) Classifier on the Diabetes Dataset for binary classification, comparing their performance and understanding their strengths and weaknesses.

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

### Dataset:
- **Diabetes Dataset:** Contains medical diagnostic measurements for diabetes prediction (Pima Indians Diabetes Database)

### Installation Command:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 3. THEORY

### 3.1 Introduction to Classification

Classification is a supervised learning task where the goal is to predict the categorical class label of new observations based on past observations. It involves learning a mapping function from input features to discrete output categories.

**Types of Classification:**
- Binary Classification (2 classes)
- Multiclass Classification (3+ classes)
- Multilabel Classification (multiple labels per instance)

### 3.2 Decision Tree Classifier

#### **3.2.1 Concept and Structure**

A Decision Tree is a flowchart-like tree structure where:
- **Internal nodes** represent features (attributes)
- **Branches** represent decision rules
- **Leaf nodes** represent outcomes (class labels)

**Tree Components:**
- **Root Node:** Topmost node, represents entire dataset
- **Decision Nodes:** Nodes where data splits
- **Leaf/Terminal Nodes:** Final outcomes (predictions)
- **Branches:** Connections between nodes (decision paths)

#### **3.2.2 How Decision Trees Work**

**Training Process:**
1. Select best feature to split data
2. Create decision node for that feature
3. Split dataset into subsets
4. Recursively repeat for each subset
5. Stop when stopping criteria met

**Prediction Process:**
1. Start at root node
2. Follow decision rules based on feature values
3. Traverse down the tree
4. Reach leaf node
5. Return class label of leaf

#### **3.2.3 Splitting Criteria**

**Gini Impurity:**
```
Gini = 1 - Σ(pᵢ²)
```
Where pᵢ is probability of class i

- Range: [0, 0.5] for binary classification
- 0 = pure node (all same class)
- 0.5 = maximum impurity (equal distribution)
- Default in scikit-learn
- Favors larger partitions

**Entropy (Information Gain):**
```
Entropy = -Σ(pᵢ × log₂(pᵢ))
Information Gain = Entropy(parent) - Weighted_Average(Entropy(children))
```

- Range: [0, 1] for binary classification
- 0 = pure node
- 1 = maximum entropy
- Based on information theory
- Can produce more balanced trees

**Classification Error:**
```
Error = 1 - max(pᵢ)
```

- Least sensitive to node purity changes
- Rarely used in practice

#### **3.2.4 Stopping Criteria**

**Pre-pruning (Early Stopping):**
- Maximum tree depth reached
- Minimum samples required to split
- Minimum samples required in leaf
- Maximum number of leaf nodes
- Minimum impurity decrease

**Post-pruning:**
- Build full tree first
- Remove branches that don't improve validation performance
- More computationally expensive
- Generally produces better results

#### **3.2.5 Hyperparameters**

**max_depth:**
- Maximum depth of tree
- Controls overfitting
- Deeper trees can overfit

**min_samples_split:**
- Minimum samples required to split node
- Higher values prevent overfitting
- Default: 2

**min_samples_leaf:**
- Minimum samples required in leaf node
- Smooths model, prevents overfitting
- Default: 1

**max_features:**
- Number of features to consider for split
- Can be integer, float, or 'auto', 'sqrt', 'log2'
- Introduces randomness

**criterion:**
- Split quality measure
- 'gini' or 'entropy'
- Usually minimal performance difference

#### **3.2.6 Advantages**

- Easy to understand and interpret
- Requires little data preprocessing
- Handles both numerical and categorical data
- No need for feature scaling
- Can capture non-linear relationships
- Feature importance readily available
- Performs well with imbalanced datasets
- Fast prediction after training

#### **3.2.7 Disadvantages**

- Prone to overfitting
- Unstable (small data variations cause different trees)
- Can create biased trees with imbalanced classes
- Greedy algorithm (may not find global optimum)
- Not suitable for extrapolation
- Can be computationally expensive for large datasets

### 3.3 K-Nearest Neighbors (KNN) Classifier

#### **3.3.1 Concept and Algorithm**

KNN is a non-parametric, instance-based learning algorithm that classifies new data points based on similarity to training examples.

**Core Principle:**
"Similar instances should have similar labels"

**Algorithm Steps:**
1. Load training data
2. Choose K (number of neighbors)
3. For each test instance:
   - Calculate distance to all training instances
   - Find K nearest neighbors
   - Take majority vote of their labels
   - Assign predicted class

#### **3.3.2 Distance Metrics**

**Euclidean Distance (Most Common):**
```
d(x, y) = √(Σ(xᵢ - yᵢ)²)
```
- Straight-line distance
- Sensitive to scale
- Assumes features are equally important

**Manhattan Distance (L1 Norm):**
```
d(x, y) = Σ|xᵢ - yᵢ|
```
- Sum of absolute differences
- Less sensitive to outliers
- Works well in high dimensions

**Minkowski Distance (Generalized):**
```
d(x, y) = (Σ|xᵢ - yᵢ|ᵖ)^(1/p)
```
- p=1: Manhattan
- p=2: Euclidean
- p=∞: Chebyshev

**Hamming Distance:**
- For categorical variables
- Count of differing attributes

**Cosine Similarity:**
- Measures angle between vectors
- Common in text classification
- Scale-invariant

#### **3.3.3 Choosing K Value**

**Small K (e.g., K=1):**
- More sensitive to noise
- Complex decision boundaries
- Lower bias, higher variance
- Risk of overfitting

**Large K:**
- Smoother decision boundaries
- Less sensitive to outliers
- Higher bias, lower variance
- Risk of underfitting

**Guidelines:**
- K should be odd for binary classification (avoids ties)
- Common practice: K = √n (where n = training samples)
- Use cross-validation to find optimal K
- Typically test K from 1 to 30

**Optimal K Selection:**
- Plot accuracy vs K
- Choose K with best test accuracy
- Consider elbow point in error curve

#### **3.3.4 KNN Characteristics**

**Instance-Based Learning:**
- Lazy learner (no training phase)
- Stores all training data
- Computation happens during prediction

**Non-Parametric:**
- Makes no assumptions about data distribution
- Flexible decision boundaries
- Adapts to any pattern

**Memory-Based:**
- Requires storing entire dataset
- Can be memory intensive
- Slow predictions for large datasets

#### **3.3.5 Feature Scaling Importance**

KNN is distance-based, so feature scaling is crucial:

**Example:**
```
Feature 1: Age (0-100)
Feature 2: Income ($0-$1,000,000)
```
Without scaling, income dominates distance calculation.

**Solution:**
- Standardization (Z-score)
- Min-Max normalization
- Ensures equal feature contribution

#### **3.3.6 Weighted KNN**

Instead of simple majority vote, weight neighbors by distance:

**Uniform Weights:**
- All neighbors have equal vote
- Default behavior

**Distance Weights:**
- Closer neighbors have more influence
- Weights = 1 / distance
- Reduces impact of distant neighbors

#### **3.3.7 Advantages**

- Simple to understand and implement
- No training phase (fast training)
- Naturally handles multiclass problems
- No assumptions about data distribution
- Effective with sufficient training data
- Can adapt to any pattern
- Good for real-time predictions with small datasets

#### **3.3.8 Disadvantages**

- Slow prediction for large datasets
- Memory intensive (stores all data)
- Sensitive to irrelevant features
- Requires feature scaling
- Sensitive to noise and outliers
- Curse of dimensionality (poor in high dimensions)
- Computationally expensive
- Doesn't provide feature importance

### 3.4 Curse of Dimensionality

As dimensionality increases:
- Distance between points becomes similar
- Nearest neighbors become less meaningful
- More data required for reliable predictions
- Computational cost increases exponentially

**Solutions:**
- Feature selection
- Dimensionality reduction (PCA)
- Feature engineering
- Use domain knowledge

### 3.5 Model Evaluation Metrics

#### **3.5.1 Confusion Matrix Components**

```
                Predicted
                 0    1
Actual    0     TN   FP
          1     FN   TP
```

#### **3.5.2 Performance Metrics**

**Accuracy:** (TP + TN) / Total
- Overall correctness
- Can be misleading with imbalanced classes

**Precision:** TP / (TP + FP)
- Quality of positive predictions
- Important when FP is costly

**Recall:** TP / (TP + FN)
- Coverage of actual positives
- Important when FN is costly

**F1-Score:** 2 × (Precision × Recall) / (Precision + Recall)
- Harmonic mean of precision and recall
- Balances both metrics

**AUC-ROC:** Area Under ROC Curve
- Threshold-independent metric
- Higher is better (max = 1.0)

### 3.6 Comparison: Decision Tree vs KNN

| Aspect | Decision Tree | KNN |
|--------|--------------|-----|
| Training | Fast (builds tree) | Instant (stores data) |
| Prediction | Fast | Slow (computes distances) |
| Memory | Low (stores tree) | High (stores all data) |
| Interpretability | High (visual tree) | Low (black box) |
| Scaling Required | No | Yes |
| Handles Outliers | Moderate | Sensitive |
| Feature Importance | Yes | No |
| Overfitting Risk | High | Depends on K |
| Categorical Data | Native support | Needs encoding |
| Missing Values | Can handle | Needs imputation |

### 3.7 Use Cases

#### **3.7.1 Decision Trees**

- Medical diagnosis
- Credit approval
- Customer segmentation
- Risk assessment
- Loan default prediction
- Any domain requiring interpretability

#### **3.7.2 KNN**

- Recommendation systems
- Pattern recognition
- Image classification
- Anomaly detection
- Missing value imputation
- Handwriting recognition

---

## 4. CONCLUSION

This experiment successfully implemented and compared Decision Tree and K-Nearest Neighbors classifiers on the Diabetes dataset.

### Key Findings:

**Decision Tree Performance:**
- Achieved good accuracy on diabetes prediction
- Provided interpretable decision rules
- Generated clear visualization of decision paths
- Identified important features (e.g., glucose, BMI, age)
- Required minimal preprocessing
- Fast prediction time
- Showed feature importance rankings

**KNN Performance:**
- Achieved competitive accuracy after finding optimal K
- K-value selection significantly impacted performance
- Required feature scaling for optimal results
- Demonstrated smooth decision boundaries
- Memory-intensive for large datasets
- Slower prediction compared to Decision Tree

### Model Comparison Results:

Based on our implementation:
- Both models achieved similar accuracy levels
- Decision Tree provided better interpretability
- KNN required more computational resources
- Decision Tree was faster for predictions
- KNN was more sensitive to feature scaling
- Decision Tree handled the data structure well

### Technical Skills Developed:

1. **Model Implementation:**
   - Decision Tree construction and tuning
   - KNN implementation with distance metrics
   - Hyperparameter optimization
   - Model training and prediction

2. **Data Preprocessing:**
   - Feature scaling (StandardScaler)
   - Train-test splitting with stratification
   - Missing value analysis
   - Data exploration and visualization

3. **Model Evaluation:**
   - Confusion matrix interpretation
   - Multiple metric calculation
   - ROC curve analysis
   - Comparative performance assessment

4. **Hyperparameter Tuning:**
   - Decision Tree depth optimization
   - Optimal K selection for KNN
   - Cross-validation techniques
   - Performance vs complexity tradeoff

5. **Visualization:**
   - Decision tree structure
   - Feature importance plots
   - Confusion matrices
   - ROC curves
   - Accuracy vs K plots

### Best Practices Applied:

1. Split data before preprocessing to prevent data leakage
2. Use stratified splitting for imbalanced classes
3. Scale features for distance-based algorithms
4. Evaluate multiple metrics beyond accuracy
5. Visualize results for better understanding
6. Test multiple hyperparameter values
7. Compare models on same evaluation criteria
8. Document model performance systematically

### Practical Insights:

**When to Use Decision Trees:**
- Need for model interpretability
- Mixed data types (numerical and categorical)
- Fast predictions required
- Feature importance needed
- Explanation to stakeholders required

**When to Use KNN:**
- Non-linear decision boundaries
- Small to medium datasets
- Real-time learning required (new data easily added)
- No assumptions about data distribution
- Simple baseline model needed

### Real-World Applications:

**Healthcare:**
- Disease diagnosis and prediction
- Patient risk stratification
- Treatment recommendation
- Medical image analysis

**Finance:**
- Credit scoring
- Fraud detection
- Customer churn prediction
- Risk assessment

**E-commerce:**
- Product recommendation
- Customer segmentation
- Demand forecasting
- Price optimization

**Marketing:**
- Customer targeting
- Campaign effectiveness
- Lead scoring
- Behavior prediction

### Limitations and Challenges:

**Decision Tree:**
- Prone to overfitting without pruning
- Unstable (small changes cause different trees)
- Bias toward features with more levels
- Greedy algorithm (may not find optimal solution)

**KNN:**
- Computationally expensive for large datasets
- Memory intensive
- Sensitive to irrelevant features
- Poor performance in high dimensions
- Requires careful K selection

### Future Enhancements:

1. **Ensemble Methods:**
   - Random Forest (multiple decision trees)
   - Gradient Boosting
   - Bagging with KNN

2. **Advanced Techniques:**
   - Feature engineering
   - Dimensionality reduction (PCA)
   - Cross-validation for robust evaluation
   - Grid search for hyperparameter tuning

3. **Alternative Algorithms:**
   - XGBoost, LightGBM
   - Support Vector Machines
   - Neural Networks
   - Naive Bayes

4. **Model Optimization:**
   - Cost-sensitive learning
   - Threshold optimization
   - Feature selection
   - Sampling techniques for imbalanced data

### Conclusion Summary:

Both Decision Tree and KNN classifiers are fundamental machine learning algorithms with distinct characteristics. Decision Trees excel in interpretability and speed, while KNN provides flexibility and simplicity. The choice between them depends on:
- Dataset characteristics
- Performance requirements
- Interpretability needs
- Computational constraints
- Problem domain

Understanding these algorithms provides a strong foundation for exploring more advanced machine learning techniques like ensemble methods and deep learning.

---

**Signature:**

Student Name: ___________________

Roll No: ___________________

Date: ___________________

Faculty Signature: ___________________
