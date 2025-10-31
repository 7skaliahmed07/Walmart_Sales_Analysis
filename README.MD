 🏪 Walmart Weekly Sales Analysis

 📘 Overview
This project explores Walmart’s weekly sales data to understand performance trends, relationships between economic factors, and store-level insights.  
The dataset includes multiple files (`train.csv`, `stores.csv`, `features.csv`, `test.csv`) that are merged to form a complete picture of store and department performance over time.

---

 📂 Dataset Files

| File | Description |
|------|--------------|
| train.csv | Weekly sales data by store and department |
| test.csv | Same as train but without target (used for predictions) |
| features.csv | External factors such as temperature, fuel prices, markdowns, CPI, and unemployment |
| stores.csv | Store-level details (store type and size) |
| sampleSubmission.csv | Template for prediction submission (for competition use) |

---

 🧩 Key Columns

| Column | Meaning |
|---------|----------|
| Store | Store identifier |
| Dept | Department identifier |
| Date | Week of sale |
| Weekly_Sales | Weekly sales value (target variable) |
| IsHoliday | Whether that week included a holiday |
| Temperature | Average weekly temperature for the region |
| Fuel_Price | Average regional fuel price |
| MarkDown1–5 | Promotional discounts for that week |
| CPI | Consumer Price Index (inflation indicator) |
| Unemployment | Regional unemployment rate |
| Type | Store type (A, B, or C) |
| Size | Store size in square feet |

---

 ⚙️ Steps Performed

 1. Data Loading
- Loaded all CSV files using `pandas.read_csv()`
- Inspected column names, data types, and sample rows

 2. Data Merging
- Merged `train`, `stores`, and `features` on `Store` and `Date`
- Converted `Date` column to datetime format
- Removed duplicate columns (`IsHoliday_x`, `IsHoliday_y`)

 3. Data Cleaning
- Checked for missing values
- Filled numeric missing values temporarily with `0`
- Verified data types and consistency

 4. Initial Exploration
- Calculated total and average weekly sales
- Identified top-performing stores and departments
- Compared sales by store type (A/B/C)
- Analyzed holiday vs. non-holiday sales trends

 5. Feature Relationships
- Explored how temperature, fuel price, and markdowns correlate with sales
- Checked CPI and unemployment influence on weekly performance
- Generated correlation heatmaps and scatter plots for visual understanding

 6. Trend Analysis
- Examined overall sales trends over time
- Visualized total weekly sales using Matplotlib

---

 📊 Insights
- Larger Type A stores generally drive higher weekly sales.
- Holiday weeks show a noticeable sales spike.
- Markdown promotions have a moderate positive impact on weekly sales.
- Economic indicators (CPI, unemployment) show weaker direct correlation with short-term sales but may affect long-term patterns.
- Temperature and fuel prices subtly influence consumer spending behavior.

---

 🧠 Next Steps
Potential next phases to deepen the analysis:
1. Department-Level Analysis: Identify top-performing departments and seasonal patterns.
2. Promotional Effectiveness: Quantify how markdowns affect different store types.
3. Forecasting Model: Use time-series or regression models (e.g., XGBoost, Random Forest) to predict future weekly sales.
4. Dashboard Visualization: Build an interactive dashboard using Plotly or Power BI.

---

 🛠️ Tools & Libraries
- Python 3.x
- pandas for data handling  
- matplotlib / seaborn for visualization  
- numpy for numerical operations  

---

 📅 Author Workflow Summary
- Data cleaned, merged, and validated ✅  
- Core business metrics identified ✅  
- Relationships visualized and interpreted ✅  
- Ready for deeper analysis and forecasting 🚀  

---

 📎 References
- Dataset: [Walmart Store Sales Forecasting (Kaggle)](https://www.kaggle.com/datasets/yasserh/walmart-dataset)
- Inspired by Walmart’s real-world retail performance data.

---

