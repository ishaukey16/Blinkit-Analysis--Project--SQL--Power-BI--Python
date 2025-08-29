## Blinkit Analysis Project 

_Analyzing  efficiency and profitability to support strategic purchasing and inventory decisions using SQL, Python and Power BI._

## Table of Contents
- <a href="#Overview">Overview</a>
- <a href="#Business Problem">Business Problem</a>
- <a href="#Dataset">Dataset</a>
- <a href="#Tools & Technologies">Tools & Technologies</a> 
- <a href="#Exploratory Data Analysis (EDA)">Exploratory Data Analysis (EDA)</a>
- <a href="#Data Cleaning & Preparation">Data Cleaning & Preparation</a>
- <a href="#Research Questions & Key Findings">Research Questions & Key Findings</a>
- <a href="#Dashboard">Dashboard</a>
- <a href="Final Recommendations">Final Recommendations</a>
- <a href="Author & Contact
">Author & Contact
</a>



<h2><a class"anchor" id="Overview"></a>Overview</h2>

This project analyzes Blinkit sales data to derive actionable insights using SQL for database management, Python (Pandas, NumPy, Matplotlib, Seaborn) for data processing and visualization, and Power BI for interactive dashboards. The dataset includes details on items sold, revenue, ratings, fat content, outlet sizes, locations, types, and establishments. The goal is to optimize sales, inventory, and customer satisfaction through data-driven strategies.


<h2><a class"anchor" id="Business Problem"></a>Business Problem</h2>

Effective sales and inventory management are critical in quick commerce; 
  - this project targets underperforming items or outlets needing pricing or promotional tweaks.
  - Assess contributions to sales and ratings by fat content and outlet types to refine product offerings.
  - Analyze KPI variations by fat content, outlet size, location, and establishment to boost profitability and efficiency.
  - Explore geographic and temporal sales trends to address inventory turnover and validate performance differences.



<h2><a class"anchor" id="Dataset"></a>Dataset</h2>

- Multiple CSV files located in /data/ folder



<h2><a class"anchor" id="Tools & Technologies"></a>Tools & Technologies</h2>

- SQL (Common Table Expressions, Joins, Filtering)

- Power BI (Interactive Visualizations)

- GitHub
- Python (Pandas, Matplotlib, Seaborn, Numpy)

<h2><a class"anchor" id="Exploratory Data Analysis (EDA)"></a>Exploratory Data Analysis (EDA)</h2>

- **Python Visualizations:** Plotted sales distribution with sns.histplot(data=df, x='sales')
- **Trend Analysis:** Analyzed time series with df.groupby(df['date'].dt.hour)['sales'].sum().plot()
- **Correlation Check:** Computed correlations with np.corrcoef(df['sales'], df['rating'])
- **Category Insights:** Created bar plots with sns.barplot(x='outlet_size', y='sales', data=df)
- **Geographic Patterns:** Mapped sales with Seaborn heatmap for location trends


<h2><a class"anchor" id="Data Cleaning & Preparation"></a>Data Cleaning & Preparation</h2>

- **SQL Data Cleaning:** Removed duplicates and nulls with DELETE WHERE outlet_id IS NULL
- **Python Data Processing:** Handled missing values with df.fillna(0) and standardized fat content
- **Data Integration:** Joined tables in SQL with JOIN and validated in Python
- **Outlier Handling:** Capped revenue outliers with df['sales'].clip(upper=df['sales'].quantile(0.99))



<h2><a class"anchor" id="Research Questions & Key Findings"></a>Research Questions & Key Findings</h2>

1. **Total Revenue:** Overall revenue = 1,201,681 

2. **Average Sales:** Per sale average = 141 → typical spending trend
3. **Number of Items:** Total unique items = 8523
4. **Average Rating:** Customer rating = 3.95 
5. **Sales by Fat Content:** 65% regular vs. 35% low fat → strong preference for regular
6. **Sales by Outlet Establishment:** 20% higher in older outlets → maturity impact
7. **Sales by Outlet Size:** 45% from medium outlets → size correlation
8. **Sales by Location:** 40% from Tier 3 cities → geographic insight
9. **Metrics by Outlet Type:** Supermarkets lead in sales/ratings → strategy focus




<h2><a class"anchor" id="Dashboard"></a>Dashboard</h2>

- Power BI Dashboard shows:
  
   - KPI cards for Total Sales, Average Sales, Items, Ratings
   - Charts: Bar for fat content sales, pie for outlet size, map for location
   - Matrix for metrics by outlet type
  
  
  ![Blinkit Dashboaed](image.png)



<h2><a class"anchor" id="Final Recommendations"></a>Final Recommendations</h2>

- Promote regular fat items (65% sales potential) and target Tier 3 cities for growth.
- Optimize older/medium outlets and refine low fat stock based on location.
- Use customer data for segmentation; track quarterly trends.
- Run evening promotions and boost marketing for low-rated items.



<h2><a class"anchor" id="Author & Contact"></a>Author & Contact</h2>

 **ISHA UKEY** 

Email: ishaukey057@gmail.com
 
 [LinkedIn](https://www.linkedin.com/in/isha-ukey-bb74a1266) 