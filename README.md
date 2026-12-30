# 🚗 Vehicle Performance Analysis

### Exploring vehicle fuel efficiency and performance using Python

---

## 📌 Project Overview

This project focuses on analysing vehicle performance data to understand the factors that influence fuel efficiency.

Using Python and Exploratory Data Analysis (EDA), the project explores the relationship between vehicle characteristics such as cylinders, horsepower, weight, acceleration and model year with fuel efficiency measured in kilometres per litre (KMPL).

The analysis also examines differences in fuel efficiency across vehicle origins and cylinder groups.

## 🎯 Project Objectives

- Understand vehicle performance and fuel efficiency.
- Analyse the relationship between vehicle characteristics and KMPL.
- Compare fuel efficiency across different vehicle origins.
- Explore the impact of the number of cylinders on fuel efficiency.
- Identify patterns and relationships using statistical analysis and visualization.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data manipulation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Analysis and documentation |
| SciPy / Statsmodels | Statistical analysis |

## 📂 Dataset Description

The dataset contains vehicle specifications and performance-related information.

**Important columns include:**

- `Kilometer_per_liter` – Vehicle fuel efficiency.
- `cylinders` – Number of engine cylinders.
- `displacement` – Engine displacement.
- `horsepower` – Engine horsepower.
- `weight` – Vehicle weight.
- `acceleration` – Vehicle acceleration.
- `year` – Vehicle model year.
- `origin` – Country or region of vehicle origin.
- `name` – Vehicle name.

## 🔍 Analysis Performed

### 1. Data Cleaning and Preprocessing
- Examined the dataset structure.
- Checked for missing values.
- Reviewed data types and prepared columns for analysis.
- Prepared numerical variables for further exploration.

### 2. Exploratory Data Analysis (EDA)
- Explored the distribution of vehicle performance variables.
- Analysed fuel efficiency across different vehicle groups.
- Used visualizations to understand patterns and trends.

### 3. Fuel Efficiency Analysis
- Compared average KMPL across vehicle origins.
- Examined fuel efficiency across different cylinder groups.
- Explored how vehicle characteristics relate to fuel efficiency.

### 4. Correlation Analysis
- Examined relationships between numerical variables and KMPL.
- Identified positive and negative correlations.
- Used correlation analysis to understand the association between vehicle features and fuel efficiency.

### 5. Statistical Analysis
- Performed ANOVA to examine differences in fuel efficiency across cylinder groups.
- Compared average fuel efficiency across vehicle origins.
- Used statistical results to understand relationships within the dataset.

## 📊 Key Findings

1. **Vehicle Origin:** Vehicles from Origin 3 had the highest average fuel efficiency (12.95 KMPL), followed by Origin 2 (11.86 KMPL) and Origin 1 (8.54 KMPL).

2. **Number of Cylinders:** ANOVA showed a statistically significant difference in fuel efficiency across cylinder groups (p-value < 0.001).

3. **Acceleration and Model Year:** Both showed positive correlations with fuel efficiency, with correlation values of approximately 0.42 and 0.58 respectively.

## 📈 Visualizations

The project includes visualizations to explore:

- Fuel Efficiency Distribution
- KMPL by Vehicle Origin
- KMPL by Number of Cylinders
- Correlation Heatmap
- Acceleration vs KMPL
- Model Year vs KMPL
- Vehicle Weight vs KMPL
- Horsepower vs KMPL

## 💡 Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Data Grouping and Aggregation
- Correlation Analysis
- Statistical Hypothesis Testing
- ANOVA
- Data Visualization
- Insight Generation

## 🏁 Conclusion

This project helped explore the relationship between vehicle specifications and fuel efficiency.

The analysis showed that vehicle origin, cylinder groups, acceleration and model year were associated with differences in fuel efficiency.

Through Python-based data analysis and statistical techniques, the project provided insights into vehicle performance and fuel consumption patterns.
