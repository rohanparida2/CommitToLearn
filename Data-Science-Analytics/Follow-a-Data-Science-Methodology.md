# Module 8: Follow a Data Science Methodology

## 1) Steps in the Methodology

| # | Step | Purpose |
|---|------|---------|
| 1 | Business Understanding | Determine and understand the current business problem |
| 2 | Data exploration and preparation | Gather info and find a proposed solution |
| 3 | Data representation and transformation | Understand and transform the data to find insights |
| 4 | Data visualization and presentation | View and present the insights |
| 5 | Train data models | Teach the machine to predict future problems |
| 6 | Deploy data models | Use the saved model for future solutions |

- Steps 1 to 4 give a **one-time proposed solution**
- Steps 5 and 6 are **for future problem prediction**: they predict future problems using AI and predictive analytics

---

## Step 1: Business Understanding

- The data science project team examines the business problem
- They can do this using **Design Thinking**
- Design thinking is a problem-solving methodology that focuses on the user, having empathy for the user and determining the best user experience

---

## Step 2: Data Exploration and Preparation

- Data scientists identify and collect data from existing and/or new sources in a business
- This could be structured and unstructured data
- They might retrieve data from sources such as static files (spreadsheets), databases and the internet
- Then **data exploration** takes place
- The data scientist next **prepares the data**
- Data preparation is very important and the **most time-consuming step**
- It includes **cleaning or "wrangling"** the data
- They can't assume the data is ready to use. It might be:
  - Incomplete or have incorrect values
  - Corrupted with broken lines
  - Have fields in the wrong place
  - Too random or irrelevant
  - An **outlier** (a value that lies away from other values)
  - Missing a value in some fields

### Tools

- **SQL** is the most common language for extracting, organizing and managing data in a relational database, and then performing various operations on it
- A **comma separated values (CSV)** file allows data to be saved in a tabular format
- SQL query results can be exported into a CSV file

---

## Step 3: Data Representation and Transformation

- This is all about understanding the data, assessing data quality and discovering initial insights about the data
- They use many techniques, tools and various types of analysis to better represent and transform data to detect insights

### Descriptive Statistics

Quantitatively summarizes a data set. A table can describe a large and complex data set and give quick observations about:

| Measure | Question it answers |
|---------|--------------------|
| Number (N) | What's the total number of observations? |
| Mean | What's the average of a set of 2 or more numbers? |
| Median | What's the middle number or "center" in a sorted list of numbers? |
| Mode | What's the most observed value in a data set? |
| Minimum | What's the minimum extreme of a data set? |
| Maximum | What's the maximum extreme of a data set? |
| Standard deviation | How spread out is the data in relation to the mean? |

### Exploratory Visualizations

- Help make complex data more accessible and revealing
- Data scientists use initial visualizations like charts, graphs and maps to uncover distributions, find patterns and understand trends

### Transforming Data with Machine Learning

- A data scientist structures and organizes data in a format that supports the most efficient machine-learning model possible
- **Machine learning (ML)** is a branch of AI that focuses on using data and algorithms to imitate the way humans learn, gradually improving its accuracy
- A data scientist may need to transform unstructured data into "0" or "1" because ML models understand only binary digits
- Text can be broken up into words, phrases and symbols called **tokens**
- The list of tokens becomes input for further processing into numbers
- This technique is called **tokenization**, which is one of many data transformation techniques

---

## Step 4: Data Visualization and Presentation

- The culmination of a data science team's efforts to view the insights that their data transformation efforts have produced
- **Types of data visualization:** bar, line, column, etc. graphs
- Data presentation must be **meaningful, compelling and easy to interpret**
- It must show: **purpose, audience, data, context**

---

## Step 5: Train Data Models

- A data model identifies the data, data attributes and the relationships with other data
- A data model provides a generalized view of data that represents the real business scenario and data
- Data scientists use machine learning to teach a computer to solve problems
- ML allows a machine to learn from data without programming it with rules
- The machine learning algorithm **analyzes** data so it can improve its accuracy

### 3 Methods of Machine Learning

| Method | Description |
|--------|-------------|
| **Supervised learning** | Trains machines on data to build general rules that can be applied to future problems. The better the training data set, the better the output |
| **Unsupervised learning** | Trains machines on a huge volume of unlabeled or unstructured data |
| **Reinforcement learning** | Doesn't involve a specific goal. Learns from trial and error, or "learn as you go". Widely used in self-driving cars, drones and other robotic applications |

---

## Step 6: Deploy Data Models

- Once a model is saved and deployed, it can be used to continue making better predictions for future solutions