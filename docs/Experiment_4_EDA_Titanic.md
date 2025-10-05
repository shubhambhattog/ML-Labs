# Experiment 4: Exploratory Data Analysis on Titanic Dataset

**Date:** October 5, 2025

---

## 1. AIM

To perform comprehensive Exploratory Data Analysis (EDA) on the Titanic dataset to understand data characteristics, identify patterns, discover relationships between variables, and derive meaningful insights about passenger survival.

---

## 2. SOFTWARE REQUIREMENTS

### Hardware Requirements:
- Processor: Intel Core i3 or higher
- RAM: 4 GB or more
- Storage: 500 MB free space

### Software Requirements:
- **Operating System:** Windows 10/11, macOS, or Linux
- **Python:** Version 3.8 or higher
- **Jupyter Notebook:** Version 6.0 or higher
- **IDE:** VS Code, Anaconda Navigator, or Google Colab

### Python Libraries:
- **Pandas:** Version 1.3 or higher - For data manipulation
- **NumPy:** Version 1.21 or higher - For numerical operations
- **Matplotlib:** Version 3.4 or higher - For data visualization
- **Seaborn:** Version 0.11 or higher - For statistical visualizations

### Dataset:
- **Titanic Dataset:** CSV file containing passenger information including survival status, age, class, gender, fare, etc.

### Installation Command:
```bash
pip install pandas numpy matplotlib seaborn
```

---

## 3. THEORY

### 3.1 Introduction to Exploratory Data Analysis (EDA)

Exploratory Data Analysis (EDA) is a critical step in the data analysis process that involves examining datasets to summarize their main characteristics, often using statistical graphics and visualization techniques. EDA helps analysts understand data structure, detect outliers and anomalies, test underlying assumptions, and develop insights before applying machine learning models.

**Objectives of EDA:**
- Understand data structure and format
- Identify missing values and data quality issues
- Detect outliers and unusual patterns
- Discover relationships between variables
- Test statistical assumptions
- Generate hypotheses for further analysis
- Prepare data for modeling

### 3.2 The Titanic Dataset

#### **3.2.1 Historical Context**

The RMS Titanic was a British passenger liner that sank in the North Atlantic Ocean on April 15, 1912, after colliding with an iceberg during her maiden voyage from Southampton to New York City. Of the estimated 2,224 passengers and crew aboard, more than 1,500 died, making it one of the deadliest commercial peacetime maritime disasters in modern history.

#### **3.2.2 Dataset Description**

The Titanic dataset contains information about passengers aboard the ship, including demographic details, ticket information, and survival status. This dataset is widely used in data science for classification tasks and exploratory analysis.

**Key Features:**

**PassengerId:** Unique identifier for each passenger

**Survived:** Survival indicator (0 = No, 1 = Yes) - Target variable

**Pclass:** Ticket class (1 = 1st class, 2 = 2nd class, 3 = 3rd class) - Proxy for socio-economic status

**Name:** Passenger name including title (Mr., Mrs., Miss., etc.)

**Sex:** Gender (male or female)

**Age:** Age in years (fractional if less than 1)

**SibSp:** Number of siblings/spouses aboard
- Sibling: brother, sister, stepbrother, stepsister
- Spouse: husband, wife

**Parch:** Number of parents/children aboard
- Parent: mother, father
- Child: daughter, son, stepdaughter, stepson

**Ticket:** Ticket number

**Fare:** Passenger fare in British pounds

**Cabin:** Cabin number (if available)

**Embarked:** Port of embarkation
- C = Cherbourg, France
- Q = Queenstown, Ireland
- S = Southampton, England

### 3.3 EDA Process and Techniques

#### **3.3.1 Data Understanding Phase**

**Data Loading:**
- Import dataset using appropriate libraries
- Display initial rows to understand structure
- Check data types of all columns

**Data Structure Analysis:**
- Determine dataset dimensions (rows and columns)
- Identify feature types (numerical, categorical, text)
- Examine memory usage

**Data Quality Assessment:**
- Identify missing values
- Detect duplicate records
- Check for data type inconsistencies

#### **3.3.2 Univariate Analysis**

Univariate analysis examines each variable individually to understand its distribution and characteristics.

**For Categorical Variables:**

**Frequency Distribution:**
- Count occurrences of each category
- Calculate percentages
- Identify most and least common categories

**Visualizations:**
- Bar charts for category counts
- Pie charts for proportions
- Count plots

**Insights:**
- Survival rate distribution
- Class distribution
- Gender distribution
- Embarkation port distribution

**For Numerical Variables:**

**Statistical Measures:**
- Central tendency: mean, median, mode
- Dispersion: standard deviation, variance, range
- Distribution shape: skewness, kurtosis
- Quartiles and percentiles

**Visualizations:**
- Histograms for distribution
- Box plots for outliers
- Density plots for smooth distribution
- Violin plots combining box and density

**Insights:**
- Age distribution patterns
- Fare distribution and outliers
- Family size patterns

#### **3.3.3 Bivariate Analysis**

Bivariate analysis explores relationships between two variables.

**Categorical vs Categorical:**
- Cross-tabulation (contingency tables)
- Chi-square tests
- Grouped bar charts
- Stacked bar charts

**Examples:**
- Survival by gender
- Survival by class
- Gender distribution across classes

**Numerical vs Categorical:**
- Group statistics (mean, median by category)
- Box plots by category
- Violin plots
- Grouped histograms

**Examples:**
- Age distribution by survival
- Fare distribution by class
- Age distribution by gender

**Numerical vs Numerical:**
- Scatter plots
- Correlation coefficients
- Line plots
- Hexbin plots for dense data

**Examples:**
- Age vs Fare
- SibSp vs Parch
- Fare vs Survival rate

#### **3.3.4 Multivariate Analysis**

Multivariate analysis examines relationships among three or more variables simultaneously.

**Correlation Analysis:**
- Correlation matrix
- Heatmaps
- Pair plots
- Identify multicollinearity

**Feature Interactions:**
- Survival by class and gender
- Age groups by class and survival
- Family size effect on survival

**Visualizations:**
- Grouped bar charts
- Facet grids
- 3D plots
- Bubble charts

### 3.4 Data Visualization Principles

#### **3.4.1 Choosing the Right Plot**

**Distribution Plots:**
- Histogram: Frequency distribution
- Box plot: Outliers and quartiles
- Violin plot: Distribution shape
- KDE plot: Smooth density

**Comparison Plots:**
- Bar chart: Categorical comparisons
- Line plot: Trends over time
- Box plot: Group comparisons

**Relationship Plots:**
- Scatter plot: Two numerical variables
- Heatmap: Correlation matrix
- Pair plot: Multiple relationships

**Composition Plots:**
- Pie chart: Part-to-whole
- Stacked bar: Cumulative comparison
- Area chart: Cumulative trends

#### **3.4.2 Visualization Best Practices**

**Clarity:**
- Clear titles and labels
- Appropriate axis scales
- Legend when needed
- Avoid chart junk

**Color:**
- Use meaningful color schemes
- Ensure accessibility (colorblind-friendly)
- Maintain consistency
- Highlight important information

**Context:**
- Provide context through annotations
- Include baselines or references
- Show data ranges
- Add statistical information

### 3.5 Common Patterns in Titanic Data

#### **3.5.1 Survival Patterns**

**Gender Effect:**
- Women had significantly higher survival rates
- "Women and children first" protocol
- Approximately 74% of women survived vs 19% of men

**Class Effect:**
- First class passengers had highest survival rate
- Third class passengers had lowest survival rate
- Socio-economic status influenced rescue priority

**Age Effect:**
- Children had higher survival rates
- Elderly passengers had lower survival rates
- Age played a role in rescue priority

**Family Size Effect:**
- Small families (2-4 members) had better survival
- Solo travelers and large families had lower survival
- Family support helped survival

**Fare Effect:**
- Higher fare passengers had better survival
- Correlation with class and cabin location
- Reflects socio-economic advantage

#### **3.5.2 Data Quality Issues**

**Missing Values:**
- Age: Missing for many passengers
- Cabin: Missing for majority (highly incomplete)
- Embarked: Few missing values

**Imputation Strategies:**
- Age: Use median by class and gender
- Cabin: Create "Unknown" category or drop
- Embarked: Use mode (most common)

**Outliers:**
- Fare: Some extremely high values
- Age: Need validation for extreme values
- Family size: Very large families rare

### 3.6 Statistical Insights

**Correlation Findings:**
- Strong negative correlation between Class and Survival
- Positive correlation between Fare and Survival
- Fare and Class are highly correlated
- Age shows weak correlation with survival

**Statistical Tests:**
- Chi-square test: Gender and Survival relationship
- T-test: Age difference between survivors and non-survivors
- ANOVA: Fare across different classes

---

## 4. CONCLUSION

This experiment successfully performed comprehensive Exploratory Data Analysis on the Titanic dataset, revealing crucial insights about passenger survival patterns.

### Key Findings:

**Survival Factors:**
1. **Gender:** The strongest predictor of survival, with women having 3-4x higher survival rate than men
2. **Class:** First class passengers had significantly higher survival rates than third class
3. **Age:** Children and young adults had better survival chances
4. **Family Size:** Passengers with small families (2-4 members) survived more
5. **Fare:** Higher fare correlated with better survival, reflecting class and cabin location

**Data Characteristics:**
- Dataset contains 891 passengers with 12 features
- Significant missing values in Age (≈20%) and Cabin (≈77%) columns
- Class imbalance: More non-survivors than survivors (≈62% vs 38%)
- Multiple categorical and numerical features
- Clear patterns of social hierarchy influencing survival

**Statistical Insights:**
- Mean survival rate: approximately 38%
- Average age: 29.7 years
- Most passengers embarked from Southampton
- Third class was the most populous
- Fare showed high variance and positive skew

### Skills Developed:

1. **Data Understanding:** Loading, inspecting, and profiling datasets
2. **Data Quality:** Identifying and handling missing values
3. **Univariate Analysis:** Examining individual variable distributions
4. **Bivariate Analysis:** Discovering relationships between variables
5. **Multivariate Analysis:** Understanding complex interactions
6. **Data Visualization:** Creating meaningful charts and graphs
7. **Statistical Analysis:** Computing descriptive statistics
8. **Pattern Recognition:** Identifying trends and anomalies
9. **Insight Generation:** Deriving actionable conclusions

### Practical Applications:

**Data Science:**
- Feature engineering for machine learning models
- Understanding variable importance
- Identifying prediction challenges

**Historical Analysis:**
- Understanding social dynamics during the disaster
- Evaluating rescue protocol effectiveness
- Documenting demographic patterns

**Business Intelligence:**
- Customer segmentation techniques
- Risk factor analysis
- Decision-making insights

### Best Practices Learned:

1. Always start with data quality assessment
2. Use appropriate visualizations for different data types
3. Examine univariate distributions before relationships
4. Look for outliers and handle them appropriately
5. Consider domain knowledge when interpreting results
6. Document assumptions and findings
7. Validate insights with statistical tests
8. Tell a story with data

### Future Work:

Based on this EDA, next steps could include:
- Feature engineering (extracting titles from names, creating family size categories)
- Building predictive models for survival classification
- Advanced statistical hypothesis testing
- Time series analysis if temporal data available
- Text analysis on names and tickets
- Network analysis of family connections

This exploratory analysis provides a solid foundation for understanding the Titanic dataset and demonstrates the critical importance of EDA in the data science workflow. The insights gained guide subsequent modeling decisions and help ensure robust, interpretable results.

---

**Signature:**

Student Name: ___________________

Roll No: ___________________

Date: ___________________

Faculty Signature: ___________________
