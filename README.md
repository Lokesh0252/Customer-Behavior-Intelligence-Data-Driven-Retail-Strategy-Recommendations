# 👨🏻‍💻Customer Behavior Data Analyst Portfolio Project
This project represents a complete, industry standard, end-to-end data analytics workflow, designed to mirror the real responsibilities of professional analysts in modern business environments. The project encompasses all critical stages of data analysis, from data preparation and modeling to insight generation, visualization, and reporting.


## 📌 Project Overview
The goal of this project is to simulate a corporate-grade end-to-end data analytics workflow, demonstrating the ability to translate raw data into strategic business intelligence by:

✅ Data Preparation,Modeling & Exploratory Data Analysis (Python): Clean and transform the raw dataset for analysis.

✅ Data Analysis (SQL): Simulate business transactions, and run queries to extract insights on customer segments, loyalty, and purchase drivers.

✅ Visualization & Insights (Power BI): Build an interactive dashboard that highlights key patterns and trends, enabling stakeholders to make data-driven decisions.

✅ Report and Presentation: Write a clear project report summarizing your key findings and business recommendations. Prepare a presentation that visually communicates insights and actionable recommendations to stakeholders.

![Project Workflow](https://github.com/Lokesh0252/Customer-Behavior-Intelligence-Data-Driven-Retail-Strategy-Recommendations)

### 🗺️ System Architecture Diagram

```mermaid
flowchart TD
    Raw[["📄 customer_shopping_behavior.csv<br/>3,900 rows · 18 columns"]]

    subgraph PY["🐍 Python — Customer_Shopping_Behavior_Analysis.ipynb"]
        direction TB
        Load["pd.read_csv()"]
        Explore["df.head() / df.info()<br/>df.describe(include='all')"]
        Null["Check nulls: df.isnull().sum()"]
        Impute["Impute missing 'Review Rating'<br/>with median rating per Category"]
        Rename["Standardize column names<br/>(lowercase + snake_case)<br/>rename purchase_amount_(usd)"]
        Feature1["Engineer 'age_group'<br/>via pd.qcut(age, q=4)"]
        Feature2["Engineer 'purchase_frequency_days'<br/>from frequency_of_purchases mapping"]
        Dedup["Drop redundant 'promo_code_used'<br/>(identical to discount_applied)"]
        Load --> Explore --> Null --> Impute --> Rename --> Feature1 --> Feature2 --> Dedup
    end

    subgraph LOAD["🔌 SQLAlchemy Engine"]
        direction TB
        Conn["create_engine()<br/>choose ONE target:"]
        PG[("PostgreSQL<br/>postgresql+psycopg2")]
        MY[("MySQL<br/>mysql+pymysql")]
        MS[("MS SQL Server<br/>mssql+pyodbc")]
        Conn --> PG
        Conn --> MY
        Conn --> MS
    end

    subgraph SQL["🗄️ SQL Analysis — customer_behavior_sql_queries.sql"]
        direction TB
        Q["10 Business Questions:<br/>Revenue by gender · Discount vs. avg spend ·<br/>Top-rated products · Shipping cost comparison ·<br/>Subscriber spend · Discount-heavy products ·<br/>Customer segmentation (New/Returning/Loyal) ·<br/>Top products per category · Repeat-buyer loyalty ·<br/>Revenue by age group"]
    end

    subgraph BI["📊 Power BI — customer_behavior_dashboard.pbix"]
        direction TB
        Connect["Connect to SQL database"]
        Dash["Interactive dashboard:<br/>customer segments, loyalty & purchase-driver trends"]
        Connect --> Dash
    end

    subgraph OUT["📑 Report & Presentation"]
        direction TB
        Report["Customer Shopping Behavior<br/>Analysis.pdf — findings & recommendations"]
        Deck["Customer-Shopping-Behavior-<br/>Analysis.pptx — stakeholder presentation"]
    end

    Raw --> Load
    Dedup -- "df.to_sql('customer', engine)" --> Conn
    PG --> Q
    MY --> Q
    MS --> Q
    Q --> Connect
    Dash --> Report
    Dash --> Deck
```

## 🛠️ How to Use This Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/Lokesh0252/Customer-Behavior-Intelligence-Data-Driven-Retail-Strategy-Recommendations.git
   cd Customer Behavior Intelligence Data-Driven Retail Strategy Recommendations
   ```
2. **Open Customer_Shopping_Behavior_Analysis.ipynb notebook**

    This file contains:

      - Data Import

      - Data exploration

      - Data cleaning

      - Connection to SQL Database
  
3. **Load the data from Python notebook into MySQL/PostgreSQL/MS SQL Server**

      - Create a database in SQL

      - Run Python code to load data into SQL database
  
      - Open **customer_behavior_sql_queries.sql**
  
      - Answer Business Questions using SQL Queries 
      
4. **Connect the SQL Database to Power BI**

      - Open **customer_behavior_dashboard.pbix**
   
      - Create interactive dashboard in Power BI
  
6. **Create Project Report and Presentation**

      - Create project report
   
      - Build presentation deck using Gamma AI



