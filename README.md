# 📊 EV Stock Market Data Analysis using Python

## 📌 Project Overview
This project focuses on analyzing stock market data of companies related to the Electric Vehicle (EV) sector using Python. The aim of the project is to explore, analyze, and visualize stock data to extract meaningful insights.

The project covers data cleaning, exploratory data analysis (EDA), visualization, statistical analysis, and regression.

---

## 📁 Dataset
The dataset contains stock market data of the following companies:
- Apple Inc. (AAPL)
- Microsoft Corporation (MSFT)
- Tesla, Inc. (TSLA)

### Features included:
- Open Price
- High Price
- Low Price
- Close Price
- Volume
- Date

---

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy

---

## 🔍 Project Workflow

### 1. Data Loading
- Loaded dataset using `pandas.read_csv()`
- Handled multi-level columns

### 2. Data Cleaning
- Flattened column names
- Converted date column into proper format
- Removed duplicate entries
- Checked missing values

### 3. Exploratory Data Analysis (EDA)
- Summary statistics using `describe()`
- Correlation analysis using `corr()`
- Outlier detection using IQR method

### 4. Data Visualization
Various plots were used to understand the data:

- Scatter Plot → Relationship between AAPL and TSLA  
- Histogram → Distribution of TSLA prices  
- Line Plot → Price trend over time  
- Bubble Plot → Multi-variable visualization  
- Box Plot → Spread and outliers  
- Bar Plot → Company comparison  
- Heatmap → Correlation between variables  
- Pie Chart → Distribution comparison  

### 5. Statistical Analysis
- Performed Hypothesis Testing using t-test  
- Calculated Z-score  
- Analyzed data distribution  

### 6. Regression Analysis
- Implemented Linear Regression manually  
- Derived equation: `y = mx + c`  
- Visualized using regression plot  

---

## 📊 Key Insights
- Stock prices of companies show positive correlation  
- Data visualization helps in identifying patterns clearly  
- Outliers exist due to natural stock fluctuations  
- Regression shows a linear relationship between stocks  

---

## 📈 Results
- Successfully analyzed stock relationships  
- Visualized trends and distributions  
- Applied statistical methods for better understanding  

---

## 🚀 Future Scope
- Include more EV companies for analysis  
- Apply advanced machine learning models  
- Use real-time data from APIs  
- Build interactive dashboards  

---

## 📚 References
- https://pandas.pydata.org/
- https://numpy.org/
- https://matplotlib.org/
- https://seaborn.pydata.org/
- https://docs.scipy.org/

---

## 👨‍💻 Author
Sekhar Pragada  
B.Tech Computer Science Engineering  

---

## 📌 Note
This project is developed for academic purposes and demonstrates the application of data science concepts on real-world datasets.