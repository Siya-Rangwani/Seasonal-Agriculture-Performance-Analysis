[README.md](https://github.com/user-attachments/files/36873896/README.md)
# 🌾 Seasonal Agriculture Performance Analysis

A Python-based data analytics project that explores seasonal agricultural performance through data cleaning, exploratory data analysis (EDA), derived metrics, correlation analysis, one-way ANOVA, and visualizations.

> Dataset included in this repository: **4,000 rows × 28 columns**.

## 📌 Project Objective

To examine how agricultural performance indicators vary across seasons and explore relationships between environmental conditions, farming practices, yield, profitability, and water efficiency.

## 📂 Repository Structure

```text
Seasonal-Agriculture-Performance-Analysis/
│
├── data/
│   └── seasonal_agriculture_performance_dataset.csv   # Add dataset here
│
├── visualizations/
│   └── Generated charts will be placed here (after setup)
│
├── outputs/
│   ├── season_means.csv
│   ├── correlation_matrix.csv
│   └── season_anova_results.csv
│
├── seasonal_agriculture_analysis.py
├── requirements.txt
├── .gitignore
└── README.md
```

## 🛠️ Tools & Libraries

- Python
- Pandas — data loading, cleaning, grouping, and summaries
- NumPy — numerical calculations and derived metrics
- Matplotlib — charts and visualizations
- SciPy — one-way ANOVA statistical testing

## 🔍 Analysis Performed

### 1. Data Understanding
- Dataset dimensions and column names
- Data types
- Missing-value counts
- Duplicate-row count
- Descriptive statistics

### 2. Data Cleaning
- Removal of duplicate records
- Trimming whitespace from text fields
- Conversion of numeric-looking text columns

### 3. Derived Metrics
- Calculated profit from revenue and total cost, when those columns are available
- Profit margin percentage, when profit and revenue columns are available

### 4. Seasonal Analysis
Compares available indicators by season, such as:
- Yield and production
- Market price, cost, revenue, and profit
- Water usage and water efficiency
- Disease/pest risk
- Rainfall, temperature, humidity, and soil moisture
- Fertilizer and pesticide usage

### 5. Correlation Analysis
Creates a correlation matrix for numeric variables and displays the strongest absolute correlations for selected outcomes such as yield, profit, and water efficiency.

### 6. Statistical Testing
Uses one-way ANOVA to test whether selected numeric indicators differ across season groups. Statistical significance is flagged at the 0.05 level.

### 7. Visualizations
The script is designed to generate:
- Average yield, profit, revenue, and cost by season
- Water efficiency and disease/pest risk by season
- Scatter plots comparing environmental/farming variables with yield
- Yield and water-efficiency comparisons by irrigation method, when available

## ▶️ How to Run

### 1. Clone or download this repository

```bash
git clone <your-repository-url>
cd Seasonal-Agriculture-Performance-Analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Add the dataset

The dataset is already included at:

```text
data/seasonal_agriculture_performance_dataset.csv
```

Then open `seasonal_agriculture_analysis.py` and set:

```python
DATA_FILE = "data/seasonal_agriculture_performance_dataset.csv"
```

### 4. Run the analysis

```bash
python seasonal_agriculture_analysis.py
```

The script writes summary tables to `outputs/` and charts to `visualizations/`.

## 📊 Results & Key Insights

The following findings were generated from the included dataset:

- Highest average yield: **Kharif** (5.644 tonnes/ha).
- Lowest average yield: **Zaid** (4.666 tonnes/ha).
- Highest average profit: **Kharif** (INR 178,914.65).
- ANOVA indicates statistically significant seasonal differences at the 0.05 level for: **Profit_INR**, **Water_Efficiency_t_per_1000m3**, **Disease_Pest_Risk_pct**.
- ANOVA did not find statistically significant seasonal differences at the 0.05 level for: **Yield_Tonnes_Ha**.

Useful questions to explore further:

- Which season has the highest average yield?
- How do revenue, cost, and profit vary by season?
- Which variables show the strongest correlation with yield?
- Do yield, profit, or water-efficiency values differ significantly across seasons according to ANOVA?
- Which irrigation method has the highest average yield or water efficiency?

### Selected Visualizations

![Cost By Season](visualizations/cost_by_season.png)
![Disease Risk By Season](visualizations/disease_risk_by_season.png)
![Disease Risk Vs Yield](visualizations/disease_risk_vs_yield.png)
![Fertilizer Vs Yield](visualizations/fertilizer_vs_yield.png)
![Profit By Season](visualizations/profit_by_season.png)
![Rainfall Vs Yield](visualizations/rainfall_vs_yield.png) Avoid drawing conclusions from correlation alone, and interpret ANOVA results alongside its assumptions.

## 🚀 Possible Future Improvements

- Add an interactive dashboard using Power BI or Streamlit
- Add more robust statistical assumption checks and post-hoc comparisons
- Explore predictive models for yield estimation
- Compare results across crop types, regions, or years, if those fields exist in the dataset

## 👩‍💻 Author

**Siya Rangwani**  
B.Tech Electrical Engineering | Data Analytics & Applied Python

---

*This repository documents an exploratory data analysis project. Findings should be added only after validating them against the dataset.*
