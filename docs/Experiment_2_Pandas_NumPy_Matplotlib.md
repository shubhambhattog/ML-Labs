# Experiment 2: Pandas, NumPy, and Matplotlib Methods

**Date:** October 5, 2025

---

## 1. AIM

To implement and demonstrate various methods and functionalities of Pandas, NumPy, and Matplotlib libraries for data manipulation, numerical computing, and data visualization.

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
- **NumPy:** Version 1.21 or higher - For numerical computing
- **Pandas:** Version 1.3 or higher - For data manipulation and analysis
- **Matplotlib:** Version 3.4 or higher - For data visualization
- **Seaborn:** Version 0.11 or higher - For enhanced visualizations (optional)

### Installation Command:
```bash
pip install numpy pandas matplotlib seaborn
```

---

## 3. THEORY

### 3.1 Introduction to Data Science Libraries

The Python ecosystem provides powerful libraries for data science and analytics. NumPy, Pandas, and Matplotlib form the foundation of data analysis in Python, offering efficient data structures, numerical operations, and visualization capabilities.

### 3.2 NumPy (Numerical Python)

#### **3.2.1 Overview**

NumPy is the fundamental package for scientific computing in Python. It provides support for large, multi-dimensional arrays and matrices, along with a collection of mathematical functions to operate on these arrays efficiently.

#### **3.2.2 Key Features**

**ndarray (N-dimensional Array):**
- Homogeneous multidimensional array
- Fixed size at creation
- Efficient storage and operations
- Contiguous memory allocation

**Broadcasting:**
- Performs operations on arrays of different shapes
- Eliminates need for explicit loops
- Memory efficient and faster execution

**Vectorization:**
- Operations performed on entire arrays
- Eliminates Python loops
- Significantly faster than iterative operations

**Universal Functions (ufuncs):**
- Fast element-wise operations
- Mathematical, trigonometric, logical functions
- Supports array broadcasting

#### **3.2.3 Core Functionalities**

**Array Creation:**
- `np.array()` - Create from lists
- `np.zeros()`, `np.ones()` - Create filled arrays
- `np.arange()` - Create ranges
- `np.linspace()` - Create evenly spaced values
- `np.random` module - Generate random arrays

**Array Manipulation:**
- Reshaping: `reshape()`, `flatten()`, `ravel()`
- Stacking: `vstack()`, `hstack()`, `concatenate()`
- Splitting: `split()`, `hsplit()`, `vsplit()`
- Transposing: `transpose()`, `T`

**Mathematical Operations:**
- Arithmetic: `+`, `-`, `*`, `/`, `**`
- Statistical: `mean()`, `median()`, `std()`, `var()`
- Aggregations: `sum()`, `min()`, `max()`, `cumsum()`
- Linear Algebra: `dot()`, `matmul()`, `linalg` module

**Indexing and Slicing:**
- Integer indexing
- Boolean indexing
- Fancy indexing
- Slicing for subarrays

**Use Cases:** Scientific computing, image processing, signal processing, linear algebra, machine learning.

### 3.3 Pandas (Panel Data)

#### **3.3.1 Overview**

Pandas is a powerful data manipulation and analysis library built on top of NumPy. It provides high-level data structures and tools for working with structured data efficiently.

#### **3.3.2 Key Data Structures**

**Series:**
- One-dimensional labeled array
- Can hold any data type
- Index-based access
- Similar to a column in a spreadsheet

**DataFrame:**
- Two-dimensional labeled data structure
- Columns can have different types
- Similar to SQL table or Excel spreadsheet
- Most commonly used Pandas object

#### **3.3.3 Core Functionalities**

**Data Input/Output:**
- `read_csv()`, `read_excel()` - Read data
- `to_csv()`, `to_excel()` - Write data
- Support for JSON, SQL, HTML formats

**Data Inspection:**
- `head()`, `tail()` - View first/last rows
- `info()` - Summary information
- `describe()` - Statistical summary
- `shape`, `dtypes` - Structure information

**Data Selection:**
- `loc[]` - Label-based indexing
- `iloc[]` - Integer-based indexing
- Boolean indexing
- Column selection

**Data Cleaning:**
- `dropna()` - Remove missing values
- `fillna()` - Fill missing values
- `drop_duplicates()` - Remove duplicates
- `replace()` - Replace values

**Data Transformation:**
- `groupby()` - Group data for aggregation
- `merge()`, `join()` - Combine datasets
- `pivot()`, `pivot_table()` - Reshape data
- `apply()` - Apply functions
- `map()` - Transform values

**Data Analysis:**
- Aggregation functions: `sum()`, `mean()`, `count()`
- Statistical functions: `corr()`, `cov()`
- Time series analysis
- Window functions: `rolling()`, `expanding()`

**Use Cases:** Data cleaning, data transformation, exploratory data analysis, time series analysis, data preprocessing.

### 3.4 Matplotlib

#### **3.4.1 Overview**

Matplotlib is a comprehensive library for creating static, animated, and interactive visualizations in Python. It provides a MATLAB-like interface and offers extensive customization options.

#### **3.4.2 Architecture**

**Three Layers:**
1. **Backend Layer:** Handles rendering to different outputs
2. **Artist Layer:** Contains objects that render plots
3. **Scripting Layer:** Pyplot interface for easy plotting

#### **3.4.3 Core Plotting Functions**

**Basic Plots:**
- `plot()` - Line plots
- `scatter()` - Scatter plots
- `bar()`, `barh()` - Bar charts
- `hist()` - Histograms
- `pie()` - Pie charts
- `boxplot()` - Box plots

**Advanced Plots:**
- `contour()`, `contourf()` - Contour plots
- `imshow()` - Images and heatmaps
- `subplot()` - Multiple plots
- `subplots()` - Grid of plots

**Customization:**
- Titles, labels, legends
- Colors, markers, line styles
- Grid, axes, ticks
- Annotations and text
- Figure size and resolution

**Plot Types:**
- Statistical plots
- Distribution plots
- Relationship plots
- Time series plots
- 3D plots

#### **3.4.4 Integration with Pandas**

Pandas provides plotting methods that use Matplotlib as backend:
- `df.plot()` - Generic plotting
- `df.plot.line()`, `df.plot.bar()`, etc.
- Direct plotting from DataFrames
- Automatic labeling from column names

**Use Cases:** Data visualization, exploratory analysis, presentation graphics, publication-quality figures.

### 3.5 Workflow Integration

These three libraries work seamlessly together:
1. **NumPy:** Provides efficient numerical operations
2. **Pandas:** Offers high-level data manipulation on NumPy arrays
3. **Matplotlib:** Visualizes data from Pandas DataFrames and NumPy arrays

**Typical Data Science Workflow:**
```
Data Loading (Pandas) → Data Cleaning (Pandas) → 
Numerical Operations (NumPy) → Analysis (Pandas) → 
Visualization (Matplotlib)
```

---

## 4. CONCLUSION

This experiment successfully demonstrated the implementation and usage of three fundamental Python libraries for data science:

### Key Learnings:

**NumPy:**
- Efficient numerical operations on large arrays
- Broadcasting and vectorization improve performance
- Foundation for scientific computing in Python
- Eliminates need for explicit loops in many operations

**Pandas:**
- Powerful data manipulation and analysis capabilities
- Intuitive DataFrame structure for tabular data
- Comprehensive functions for data cleaning and transformation
- Seamless handling of missing data and time series

**Matplotlib:**
- Versatile visualization capabilities
- Extensive customization options
- Integration with Pandas for easy plotting
- Publication-quality figure generation

### Practical Applications:

1. **Data Analysis:** Loading, cleaning, and analyzing datasets
2. **Scientific Computing:** Numerical computations and simulations
3. **Machine Learning:** Data preprocessing and feature engineering
4. **Business Intelligence:** Creating reports and dashboards
5. **Research:** Statistical analysis and visualization
6. **Financial Analysis:** Time series analysis and forecasting

### Best Practices:

- Use NumPy for numerical operations and large arrays
- Use Pandas for structured data manipulation
- Use Matplotlib for creating visualizations
- Combine all three for comprehensive data analysis workflows
- Vectorize operations for better performance
- Choose appropriate data structures based on use case

These libraries form the backbone of the Python data science ecosystem and are essential tools for any data scientist, analyst, or researcher. Mastery of these tools enables efficient data analysis, visualization, and insight generation from complex datasets.

---

**Signature:**

Student Name: ___________________

Roll No: ___________________

Date: ___________________

Faculty Signature: ___________________
