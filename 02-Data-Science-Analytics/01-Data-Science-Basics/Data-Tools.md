# Module 11: Tools to Analyze and Visualize Data

## 1) MS Excel
- A spreadsheet application created by Microsoft
- The **most used tool for data analysis**
- Manipulate and clean the data in rows and columns
- Features such as filtering, formulas and pivot tables
- Different charts are there: pie, bar, line, scatter plot
- Built-in templates

## 2) Google Sheets
- A free tool to perform tasks like entering, analyzing and visualizing data

## 3) SQL
- The **standard language** to communicate with databases
- It's a **query language**
- The purpose is to ask questions or "query" or modify its content
- Commands such as `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `CREATE` and `DROP`

### SQL Commands: SELECT

```sql
SELECT first, last
FROM empinfo
WHERE last LIKE '%s';
```

- `LIKE` is an operator that allows you to select only rows that are "like" what you specify
- `%` is a **wildcard** to match any possible character that might appear before or after the characters specified
- This query returns the first and last names of employees whose last name ends with "s"

## 4) NoSQL
- **Not only SQL**
- Works with **unstructured data** in non-relational databases
- Useful for big data and real-time web apps
- **Eg:** Twitter (now X) collects terabytes of users' data using NoSQL

## 5) Python
- A free, open source and general-purpose programming language
- Large libraries like pandas, etc.

## 6) IBM Watson Studio
- An **IDE** (Integrated Development Environment)
- Pulls together the most useful development and analytic tools

## 7) Tableau
- Most popular data visualization software to derive informative and meaningful insights from data

## 8) Matplotlib
- A library for plots in Python
- Scatter plots, histograms, bar charts
- Visualizations can be static, animated and interactive

## 9) Apache Spark
- Open source, multi-language analytics engine
- Useful for large data sets

## 10) Jupyter Notebook
- An open source web application
- Contains live code, visualizations, equations and text

## 11) R and RStudio
- **R** is a free programming language
- There are hundreds of useful packages in R that help with data visualization, such as **ggplot2**
- **RStudio** is the development environment used to work with R

## 12) Scala
- A programming language that supports OOP (object-oriented programming)

## 13) IBM SPSS Statistics
- Covers everything from planning and data collection to analysis, reporting and deployment

---

## In Short: Which Tool for Which Stage?

| Stage | Key question | Tools |
|-------|--------------|-------|
| **1. Collect and clean data** (structured or unstructured) | Where is the data? Is it the right data? What needs to change? | SQL, NoSQL, Excel, Google Sheets |
| **2. Analyze the data** | What does the data tell us? | Python, IBM Watson Studio, IBM SPSS, RStudio |
| **3. Validate analysis and model** | Do the results make sense? | Python, RStudio, IBM Watson Studio, IBM SPSS |
| **4. Visualize data** | How do we present the insights? | Tableau, Matplotlib, MS PowerPoint |