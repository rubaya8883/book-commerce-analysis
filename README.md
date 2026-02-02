\# 📚 Book Commerce Data Analysis Project



\## 📌 Project Overview

This project simulates a real-world \*\*bookstore commerce system\*\* using bestselling Amazon book data.  

The objective is to demonstrate \*\*data cleaning, data normalization, relational data modeling, SQL-based analysis, and business intelligence reporting\*\* using Tableau.



The project showcases an end-to-end analytics workflow:

\- Cleaning and preparing raw data

\- Normalizing data into relational tables

\- Generating synthetic customers and transactions

\- Performing SQL analysis in PostgreSQL

\- Creating interactive dashboards in Tableau





\## 📊 Data Source

\*\*Original Dataset:\*\*  

Amazon Top 100 Bestselling Books (2009–2021)  

Source: Kaggle  



\*\*Raw file location in this repository:\*\*  

data/raw/Amazon\_top100\_bestselling\_books\_2009to2021.xlsx






\## 🧹 Data Cleaning \& Normalization

The original dataset contained repeated information such as author names, categories, and publishers.  

To reduce redundancy and support relational analysis, the data was \*\*cleaned and normalized\*\* into multiple structured tables.



\### Key steps:

\- Removed unnecessary columns

\- Handled missing and inconsistent values

\- Split data into normalized entities (books, authors, categories, suppliers)



\### Normalized tables created:

\- `books.csv`

\- `authors.csv`

\- `categories.csv`

\- `suppliers.csv`



These files are generated using Python and stored in:

data/csv\_files/






\## 🧱 Relational Data Modeling

To simulate a real commerce system, additional relational tables were created using synthetic data generation.



\### Additional tables:

\- `customers.csv`

\- `addresses.csv` (billing / shipping / both)

\- `invoices.csv`

\- `invoice\_line.csv`



Together, these tables form a \*\*relational, SQL-ready data model\*\* suitable for analytics and reporting.





\## ⚙️ Tools \& Technologies Used

\- \*\*Python (Pandas, NumPy)\*\* – data cleaning \& generation  

\- \*\*PostgreSQL\*\* – relational database \& SQL analysis  

\- \*\*SQL (Joins, Aggregations, CTEs, Window Functions)\*\*  

\- \*\*Tableau Public\*\* – data visualization \& dashboards  

\- \*\*Git \& GitHub\*\* – version control  






\## 📊 Dashboards Created (Tableau)



\### 1️⃣ Sales \& Revenue Overview

\-  Monthly Revenue & Orders

\-  Top Customers by Invoice Count

\-  Average Order Value per Customer

\-  Top 10 Books by Revenue


\### 2️⃣ Customer Behavior \& Segments

\- Customers Without Orders (KPI)

\- Customers Without Orders (Table)

\-Customer Activity (Months Active)

\- Top Customers by Total Spending

\- First Order Revenue



\### 3️⃣ Product \& Category Performance

\- Top Bestselling Books by Quantity 

\- Most popular categories by total sales

\- Percentage of total sales by category

\- Top Authors by Total Revenue 


📌 Tableau Dashboards:
- Sales & Revenue Overview: 
https://public.tableau.com/app/profile/rubaya.rabab/viz/Book_commerce_analysis/SalesRevenueOverview?publish=yes
- Customer Behavior & Segments: 
https://public.tableau.com/app/profile/rubaya.rabab/viz/Book_commerce_analysis/CustomerBehaviorSegments?publish=yes
- Product & Category Performance:
https://public.tableau.com/app/profile/rubaya.rabab/viz/Book_commerce_analysis/ProductCategoryPerformance?publish=yes



\## 📁 Project Structure

book-commerce-analysis/

│

├── code\_files/

│ ├── normalize\_best\_sell\_book\_data.ipynb

│ ├── customer\_generator.ipynb

│ ├── address\_generator\_usa.ipynb

│ ├── invoice\_generator.ipynb

│ └── invoice\_line\_generation.ipynb

│

├── data/

│ ├── raw/

│ │ └── Amazon\_top100\_bestselling\_books\_2009to2021.xlsx

│ └── csv\_files/

│ ├── books.csv

│ ├── authors.csv

│ ├── categories.csv

│ ├── suppliers.csv

│ ├── customers.csv

│ ├── addresses.csv

│ ├── invoices.csv

│ └── invoice\_line.csv

│

└── README.md





\## 🚀 Project Purpose

This project was built as part of a \*\*data analytics portfolio\*\* to demonstrate:

\- Strong SQL fundamentals

\- Relational data thinking

\- Business-focused analysis

\- Dashboard storytelling for decision-making






\## 📌 Next Improvements

\- Add ER diagram for relational schema

\- Publish Tableau dashboards publicly

\- Add advanced SQL queries for deeper insights






\*\*Author:\*\* Rubaya Rabab  

\*\*Focus:\*\* Data Analytics | SQL | Tableau | PostgreSQL



