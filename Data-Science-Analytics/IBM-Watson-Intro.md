# Module 12: Clean, Refine and Visualize Data with IBM Watson Studio

## 1) Intro to IBM Watson Studio

- Solves AI development problems
- It gives:
  1. A streamlined process for data projects
  2. A collaborative data science and ML environment
  3. A way to develop, train, manage and deploy AI-powered applications

### Key Features 

- **Projects:** a workspace that holds all the data, notebooks, models and team members for one piece of work
- **Collaboration:** team members can share assets and work on the same project
- **Multiple tools in one place:** data preparation, Jupyter notebooks, model building and deployment
- **Open source support:** works with Python, R and Scala, and libraries such as pandas and Scikit-learn
- **Cloud based:** runs on IBM Cloud, so no local installation is needed

### Typical Workflow 

| Step | What happens |
|------|--------------|
| 1. Create a project | Set up the workspace for your data work |
| 2. Add data | Upload a file (e.g. CSV) or connect to a database |
| 3. Refine data | Clean and transform it using Data Refinery |
| 4. Visualize | Explore patterns with profiles and charts |
| 5. Build and train | Create a model in a notebook or with automated tools |
| 6. Deploy | Make the model available to applications |

## 2) Data Refinery Tool

- **Interactive** and easy to use
- **Over 100 built-in operations** are available to help you transform data

### Operations

1. **Aggregate:** combine rows to produce summary values (e.g. total or average sales per region)
2. **Calculate:** create a new column from a formula using existing columns
3. **Concatenate:** join the text of two or more columns into one (e.g. first name + last name)

### Other Common Operations 

| Operation | Use |
|-----------|-----|
| Filter | Keep only rows that meet a condition |
| Sort | Order rows by a column |
| Remove | Delete columns, rows or duplicate records |
| Convert column type | Change data type, e.g. text to number or date |
| Split column | Break one column into several |
| Replace missing values | Fill or fix empty cells |
| Join / Union | Combine two data sets |

### How Data Refinery Works

- You apply operations **step by step**, and each one is added to a list of steps
- Steps can be edited, reordered or removed without touching the original data
- The steps are saved as a **Data Refinery flow**, which can be re-run on new data
- The result is saved as a new **refined data set**

## 3) Visualize Data in Data Refinery 

- **Data tab:** view and edit the rows and columns
- **Profile tab:** shows summary statistics and the distribution of each column, so you can spot missing values and outliers
- **Visualizations tab:** build charts to explore relationships and trends

## Quick Recap 

- **Watson Studio:** a collaborative environment to prepare data and build, train and deploy models
- **Data Refinery:** the tool inside it for cleaning and shaping data
- **Aggregate, Calculate, Concatenate:** three of its 100+ operations
- **Why it matters:** clean data comes first, because models are only as good as the data they learn from