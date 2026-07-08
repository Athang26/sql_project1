# 📊 SQL Job Market Analysis

A comprehensive SQL data analytics project exploring global job market trends using real-world job posting data. This project demonstrates SQL skills from beginner to advanced level by answering practical business questions related to hiring trends, salaries, technical skills, and market demand.

---

# 📁 Project Overview

The project is divided into three sections:

- 🟢 Beginner Analysis
- 🟡 Intermediate Analysis
- 🔴 Advanced Analysis

Each section focuses on progressively more advanced SQL concepts while solving real business problems.

---

# 🛠 Technologies Used

- SQL
- PostgreSQL
- Joins
- Aggregate Functions
- Window Functions
- Common Table Expressions (CTEs)
- Data Analysis
- Business Intelligence

---

# 📂 Dataset

The analysis uses four related tables:

| Table | Description |
|--------|-------------|
| company_dim | Company information |
| job_postings_fact | Job posting details |
| skill_dim | Technical skills |
| skill_job_dim | Bridge table connecting jobs and skills |

---

# 🟢 Beginner Level Analysis

## 📌 Project Overview

This section focuses on fundamental SQL concepts used to explore hiring trends, salary information, and company insights.

### Skills Used

- SELECT
- WHERE
- GROUP BY
- ORDER BY
- LIMIT
- COUNT()
- AVG()
- MAX()
- INNER JOIN
- LEFT JOIN

---

## Question 1: Which countries have the highest number of job postings?

### Business Question

Identify the countries with the largest number of advertised job postings to understand where hiring demand is strongest.

### SQL Concepts

- GROUP BY
- COUNT()
- ORDER BY

### Business Insights

- Identifies countries with the strongest hiring demand.
- Highlights major employment markets.
- Helps job seekers focus on high-opportunity locations.

---

## Question 2: Top 20 Highest-Paying Companies

### Business Question

Identify companies offering the highest average salaries across all job postings.

### SQL Concepts

- AVG()
- GROUP BY
- ORDER BY
- HAVING

### Business Insights

- Reveals premium-paying employers.
- Useful for salary benchmarking.
- Identifies organisations investing heavily in talent.

---

## Key Learnings

- Writing SQL queries
- Using aggregate functions
- Joining multiple tables
- Answering business questions with SQL

---

# 🟡 Intermediate Level Analysis

## 📌 Project Overview

This section introduces more complex SQL operations using multiple related datasets to generate business insights.

### Skills Used

- INNER JOIN
- LEFT JOIN
- COUNT(DISTINCT)
- CASE
- HAVING
- Common Table Expressions (CTEs)

---

## Question 1: Which companies hire for the largest number of unique skills?

### Business Question

Identify companies requiring the widest range of technical skills.

### SQL Concepts

- COUNT(DISTINCT)
- GROUP BY
- Multiple JOINs

### Business Insights

- Shows companies hiring across diverse technologies.
- Indicates organisations with broad technical requirements.
- Highlights businesses investing in multidisciplinary talent.

---

## Question 2: What are the Top 15 Most Requested Skills?

### Business Question

Determine which technical skills appear most frequently across job postings.

### SQL Concepts

- COUNT()
- GROUP BY
- ORDER BY

### Business Insights

The most requested skills include:

- SQL
- Python
- Excel
- Power BI
- Tableau

These insights help identify the most valuable technical skills in today's job market.

---

## Key Learnings

- Working with relational databases
- Multi-table joins
- Counting distinct values
- Business reporting using SQL

---

# 🔴 Advanced Level Analysis

## 📌 Project Overview

This section demonstrates advanced SQL techniques including ranking, window functions, analytical calculations, and Common Table Expressions.

### Skills Used

- CTEs
- Window Functions
- ROW_NUMBER()
- DENSE_RANK()
- CASE
- SUM()
- AVG()
- COUNT()
- Complex JOINs

---

## Question 1: Top 5 Skills in Each Country

### Business Question

Identify the five most requested technical skills for every country.

### SQL Concepts

- ROW_NUMBER()
- PARTITION BY
- COUNT()
- CTEs

### Business Insights

- Identifies regional demand for technical skills.
- Helps understand local hiring markets.
- Useful for professionals considering international opportunities.

---

## Question 2: Create a Skill Popularity Index

### Business Question

Develop a ranking system that measures the overall value of technical skills using:

- Frequency of appearance
- Average salary
- Remote work availability

### SQL Concepts

- Window Functions
- CASE Statements
- CTEs
- Ranking
- Aggregations

### Skill Popularity Formula

The Skill Popularity Index combines:

- Number of job postings requiring each skill
- Average salary associated with the skill
- Percentage of remote opportunities

This creates a balanced ranking that reflects both demand and market value.

### Business Insights

The index helps answer questions such as:

- Which skills are currently the most valuable?
- Which skills command the highest salaries?
- Which skills provide the greatest remote working opportunities?

---

## Key Learnings

- Window Functions
- Ranking Techniques
- Advanced SQL
- Business Intelligence Reporting
- KPI Development
- Data-Driven Decision Making

---

# 📂 Project Structure

```
SQL-Job-Market-Analysis/
│
├── Beginner/
│   ├── 01_job_postings_by_country.sql
│   ├── 02_highest_paying_companies.sql
│   └── README.md
│
├── Intermediate/
│   ├── 03_unique_skills_by_company.sql
│   ├── 04_top_requested_skills.sql
│   └── README.md
│
├── Advanced/
│   ├── 05_top_skills_each_country.sql
│   ├── 06_skill_popularity_index.sql
│   └── README.md
│
├── datasets/
│
├── images/
│
└── README.md
```

---

# 🚀 Skills Demonstrated

- SQL Query Writing
- Data Cleaning
- Data Aggregation
- Relational Database Analysis
- Business Intelligence
- Data Modelling
- Analytical Thinking
- KPI Reporting
- Window Functions
- Common Table Expressions (CTEs)
- Ranking Functions
- Data Storytelling

---

# 🎯 Project Goal

The goal of this project is to demonstrate practical SQL skills by solving real-world business problems using structured datasets. The analysis provides insights into hiring trends, salary distributions, skill demand, and regional employment patterns while showcasing progressively advanced SQL techniques suitable for Data Analyst and Business Intelligence roles.
