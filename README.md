# Hi, I'm Parag Pujari 👋

# Data Engineer | SQL Developer | Python | PySpark | Azure Data Engineering

I enjoy turning raw data into meaningful insights and building reliable data solutions.

I have professional experience in SQL and a growing hands-on portfolio in Python, PySpark, ETL development, data analytics and Microsoft Azure technologies. I focus on practical projects that demonstrate data transformation, data quality, pipeline development and business intelligence.

📍 Location: Hyderabad, India
💼 Open to: Data Engineer | SQL Developer | ETL Developer | Python Developer | Azure Data Engineer
📩 Availability: Open to relevant opportunities

### 🛠️ Technical Skills
| **Category** | **Skills & Technologies** |
|--------------|---------------------------|
| **Programming:** |Python, SQL            |
| **Data Processing**| PySpark, Pandas, NumPy|
| **Data Engineering**| ETL/ELT, Data Cleaning, Data Transformation, Data Quality, Data Pipelines|
| **Microsoft Azure** | Azure Data Factory, ADLS Gen2, Azure Databricks, Azure Synapse Analytics  |
| **Big Data** | Apache Spark, Delta Lake|
| **Databases** | SQL Server, Relational Databases |
| **Analytics & BI** | Power BI, DAX, Excel        |
| **Tools** |   Git, GitHub, Jupyter Notebook      |


### 🚀 Featured Projects

**1. Customer Support & SLA Performance Dashboard**

Tech Stack: SQL Server | Power BI | DAX | Star Schema | Data Modeling

- Analyzed 2,500+ customer support tickets across 12 months to evaluate ticket resolution, SLA compliance and operational performance.
- Designed a dimensional data model consisting of 1 fact table and 4 dimension tables to support structured analytical reporting.
- Developed 10+ SQL KPI queries covering ticket volume, backlog, resolution time, first-response time, SLA compliance and agent performance.
- Evaluated SLA performance and identified a 6-percentage-point gap between actual resolution SLA compliance (79%) and the target (85%).
- Identified an open-ticket backlog of approximately 24% and an average customer satisfaction score of 4.08/5.
- Prepared Power BI dashboard layouts and DAX implementation guidance for executive, team-performance and SLA analysis.

Key Results: 2,500+ tickets | 12 months of analysis | 10+ SQL KPI queries | 79% SLA compliance | 24% open backlog
Business Impact: Identified SLA performance gaps and operational bottlenecks to support data-driven service improvement.
  
Repository: https://github.com/paragpujari/Customer-Support-SLA-Performance-Dashboard
  
**2. Retail Sales & Profitability Analysis**

Tech Stack: SQL Server | Python | Pandas | Excel | Power BI

- Analyzed 1,200+ retail order-line records across a two-year period (2024–2025) to evaluate sales performance and profitability.
- Performed data-quality analysis to identify missing customer identifiers, duplicate records, invalid quantities and inconsistent values.
-  Developed SQL queries using JOINs, GROUP BY, aggregate functions and CASE statements to calculate revenue, profit, profit margins and sales performance.
- Used Python and Pandas for data cleaning, validation, exploratory data analysis and KPI generation.
- Analyzed product-level profitability, regional sales performance, discount impact and loss-making transactions.
- Prepared Excel KPI summaries and a Power BI dashboard implementation guide for interactive business reporting.

Key Results: 1,200+ records | 2 years of sales data | 4 analytical components (SQL, Python, Excel and Power BI) | 5 core business metrics
Business Impact: Enabled structured analysis of revenue, product profitability, discount impact and regional sales trends.
  
Repository: https://github.com/paragpujari/Retail-Sales-and-Profitability-Analysis

**3. Azure Data Engineering Pipeline**

Tech Stack: Azure Data Factory | ADLS Gen2 | Azure Databricks | PySpark | SQL | Delta Lake

- Designed an end-to-end data engineering workflow to process 1,000+ synthetic retail records using the Bronze–Silver–Gold Medallion Architecture.
- Structured data ingestion workflows using Azure Data Factory templates and Azure Data Lake Storage Gen2.
- Implemented 3-stage data processing architecture to preserve raw data, cleanse and standardize records, and generate analytics-ready datasets.
- Developed PySpark transformations for schema enforcement, null handling, duplicate detection, data standardization and business-rule validation.
- Created 3 Gold-layer analytical datasets covering daily sales, product performance and regional performance.
- Applied SQL and Delta Lake concepts for structured data storage, analytical processing and downstream reporting.
- Explored incremental-loading patterns, partitioning and data-quality validation for scalable ETL design.

Key Results: 1,000+ source records | 3 Medallion layers | 3 Gold analytical datasets | Multiple data-quality validation rules
Business Impact: Converted raw retail data into structured, analytics-ready datasets through a reusable ETL architecture.
  
Repository: https://github.com/paragpujari/Azure-Data-Engineering-Pipeline

**4. Customer Churn Prediction**

Tech Stack: Python | Pandas | Scikit-learn | Streamlit | Docker | Joblib

- Developed an end-to-end machine learning pipeline using 7,043 telecom customer records and 20 input features to predict customer churn.
- Performed data cleaning, exploratory data analysis, feature scaling, one-hot encoding and class-imbalance handling.
- Trained and evaluated 3 machine learning algorithms: Logistic Regression, Random Forest and Gradient Boosting.
- Achieved 74.7% accuracy, 76.7% recall, 61.7% F1-score and 83.0% ROC-AUC using the Random Forest model.
- Compared model performance using accuracy, precision, recall, F1-score and ROC-AUC to evaluate churn identification effectiveness.
- Identified important churn indicators, including customer tenure, contract type, total charges and monthly charges.
- Developed an interactive Streamlit application to generate churn probabilities and business recommendations.
- Containerized the application using Docker and persisted the trained model using Joblib for reproducible execution.

Key Results: 7,043 customer records | 20 features | 3 ML models | 74.7% accuracy | 76.7% recall | 61.7% F1-score | 83.0% ROC-AUC
Business Impact: Demonstrated how predictive analytics can identify customers at risk of churn and support customer-retention strategies.
  
Repository: https://github.com/paragpujari/customer-churn-ml-portfolio-project

  **5. Python and SQL ETL Automation**

Tech Stack: Python | SQL | File Processing | Database Integration | Data Validation

- Developed Python-based ETL workflows to process 50K+ records per execution, automating data extraction, cleansing, transformation and loading.
- Automated data validation, duplicate detection, missing-value handling and data standardization to improve data consistency.
- Reduced manual data-processing effort by approximately 40% through workflow automation.
- Optimized SQL queries, joins and aggregations, achieving approximately 25% improvement in query execution performance.
- Integrated Python data-processing workflows with SQL operations to support efficient and reliable data handling.

Key Results: 50K+ records per execution | ~40% reduction in manual effort | ~25% improvement in SQL query performance | Automated ETL workflows
Business Impact: Reduced manual effort by 40%, improved SQL performance by 25%, and streamlined processing of 50K+ records per execution

Repository: [https://github.com/paragpujari/Azure-Data-Engineering-Pipeline](https://github.com/paragpujari/pyspark-delta-lake-etl)

  **6. PySpark ETL Pipeline – Bronze, Silver & Gold Architecture**

Tech Stack: Python | PySpark | Apache Spark | Delta Lake | SQL

- Developed a batch ETL pipeline to process 3 related source datasets: customers, products and orders.
- Implemented a 3-layer Medallion Architecture using Bronze, Silver and Gold Delta tables.
- Applied schema enforcement, type casting, string standardization, null handling and duplicate removal to improve data consistency.
- Implemented data-quality validation to identify invalid transactions, missing keys and unmatched customer/product references.
- Designed a quarantine mechanism to store rejected records along with their rejection reasons for auditability.
- Performed inner and left joins to integrate transactional data with customer and product dimensions.
- Created 3 Gold-layer analytical tables: daily sales, product performance and customer summary.
- Applied date-based partitioning, controlled repartitioning and Delta Lake schema enforcement to support efficient data processing.
- Incorporated reusable transformation logic, configuration management, logging and basic automated tests.

Key Results: 3 input datasets | 3 Medallion layers | 3 Gold Delta tables | Data validation and quarantine processing | Automated test coverage
Business Impact: Transformed raw transactional data into clean, structured and analytics-ready datasets for downstream reporting.
  
Repository: https://github.com/paragpujari/Pyspark_ETL_Bronze_Silver_Gold

## 🎯 What I'm Focused On

- Building end-to-end **ETL/ELT pipelines** using Python, SQL and PySpark.
- Developing scalable data workflows with **Azure Data Factory, ADLS Gen2 and Azure Databricks**.
- Implementing **Bronze–Silver–Gold architecture** and Delta Lake transformations.
- Writing optimized SQL queries for complex joins, aggregations and data processing.
- Strengthening data quality through validation, cleansing and deduplication.
- Developing interactive **Power BI dashboards** and business-focused analytical solutions.
- Practising real-world data engineering problems and documenting reproducible projects.

**My Goal:** Build reliable, scalable and performance-driven data solutions that transform raw data into actionable business insights.

### 🤝 Let's Connect

- GitHub: [https://github.com/paragpujari](https://github.com/paragpujari)
- LinkedIn: [https://www.linkedin.com/in/parag-pujari/](https://www.linkedin.com/in/parag-pujari/)
- Email: [paragpujari95@gmail.com](mailto:paragpujari95@gmail.com)

I believe in learning by building practical projects and solving real-world data problems.
