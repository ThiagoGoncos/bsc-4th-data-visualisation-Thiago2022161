# US Tech Jobs Data Visualisation (2019–2024)

## Project Overview

This project was developed as part of the **Data Visualisation and Communication module** at **CCT College Dublin**.

The objective of the assignment was to analyse employment and salary trends in the **United States technology sector** using data from the **Occupational Employment and Wage Statistics (OEWS)** dataset published by the **U.S. Bureau of Labor Statistics**.

The project focuses specifically on four major technology career fields:

- Software Development
- Data Science
- AI Research
- Cybersecurity

Data from **2019 to 2024** was collected and analysed to identify patterns in **employment levels, salary distributions, and relationships between variables**.

The analysis was implemented using **Python and Jupyter Notebook**, where the datasets were cleaned, combined and visualised through several types of charts.

---

## Project Objectives

The main goal of this project was to demonstrate how data visualisation can be used to understand trends in employment and salaries in the technology sector.

The assignment focused on the following objectives:

- Preparing multiple datasets for comparison across several years
- Cleaning and organising employment and salary data
- Creating multiple visualisations to explore the data
- Identifying relationships between variables
- Interpreting patterns in employment and salary trends

The project aimed to answer questions such as:

- Which technology sectors have the highest employment levels?
- Which sectors offer the highest salaries?
- How have technology jobs evolved from 2019 to 2024?
- Is there a relationship between salary levels and employment demand?

---

## Dataset

The datasets used in this project were sourced from the **U.S. Bureau of Labor Statistics (BLS)**.

Each dataset contains occupational data for a specific year:

- all_data_M_2019.xlsx
- all_data_M_2020.xlsx
- all_data_M_2021.xlsx
- all_data_M_2022.xlsx
- all_data_M_2023.xlsx
- all_data_M_2024.xlsx

Key fields in the datasets include:

- **OCC_CODE** – occupation classification code
- **OCC_TITLE** – job title
- **TOT_EMP** – total employment
- **A_MEAN** – average annual salary
- **AREA_TITLE** – geographic area

For this project, the dataset was filtered to include only jobs related to:

- Software Development
- Data Science
- AI Research
- Cybersecurity

This helped ensure that the analysis focused specifically on the technology sector.

---

## Data Preparation

Before creating visualisations, several data preparation steps were performed.

These included:

### Dataset Consolidation

All yearly datasets from **2019 to 2024** were combined into a single dataset so that trends could be analysed across multiple years.

The datasets were merged using **pandas**.

### Data Cleaning

The data was cleaned to ensure consistency across years:

- Standardising column names
- Converting salary and employment fields to numeric format
- Removing invalid or missing values
- Filtering relevant job categories

Cleaning the data ensured that the visualisations produced accurate insights.

---

## Data Visualisation

The analysis includes **six different chart types**, each used to explore a specific aspect of the dataset.

### Bar Chart

Used to compare employment levels across different technology sectors.

This chart helps identify which sectors employ the largest number of workers.

---

### Pie Chart

Used to show the proportional distribution of jobs across the selected technology fields.

This makes it easier to see which sectors dominate the technology workforce.

---

### Histogram

Used to analyse the distribution of salaries.

The histogram helps identify salary ranges and whether most salaries are concentrated within certain ranges.

---

### Boxplot

Used to compare salary distributions across job categories.

The boxplot highlights:

- median salaries
- salary ranges
- potential outliers

---

### Scatterplot

Used to analyse the relationship between **employment levels and salaries**.

Scatterplots help determine whether jobs with higher demand also tend to offer higher salaries.

---

### Correlation Heatmap

A heatmap was used to analyse correlations between numeric variables in the dataset.

This allows the identification of strong or weak relationships between:

- employment levels
- average salary
- other numeric attributes

---

## Technologies Used

The project was implemented using the following tools and technologies.

### Python

Python was used for:

- loading and combining datasets
- data cleaning and preparation
- generating visualisations

### Jupyter Notebook

The entire analysis was implemented in a **Jupyter Notebook**, allowing code, charts and explanations to be presented together.

### Libraries

The main Python libraries used include:

- **pandas** – data cleaning and manipulation
- **matplotlib** – basic plotting
- **seaborn** – advanced visualisations
- **numpy** – numeric operations

---

## Results and Analysis

The visualisations revealed several important patterns in technology employment data.

Key observations include:

- Software development shows the largest employment numbers in the technology sector.
- Data science and AI roles have smaller workforces but higher salary levels.
- Cybersecurity roles show strong demand due to increasing security requirements.
- Salary levels tend to increase with specialised technical skills.
- Scatterplot analysis suggests that high-salary roles are often associated with specialised fields rather than large employment volumes.

Overall, the analysis demonstrates how **data visualisation helps reveal relationships and trends that are difficult to observe directly in raw data**.

---

## Learning Outcomes

This project demonstrates several important data analysis and visualisation skills:

- Data cleaning and preparation
- Combining multiple datasets
- Exploratory data analysis
- Data visualisation design
- Interpreting charts and statistical relationships
- Communicating insights through visual data storytelling

These skills are fundamental in fields such as **data analytics, business intelligence, and data science**.

---

## Author

This project was developed by **Thiago Goncalves da Costa** as part of the **Bachelor of Science in Computing and Information Technology** at **CCT College Dublin**.

During my studies, I used the institutional GitHub account associated with my student email:

2022161@student.cct.ie

Since institutional accounts and student emails may be deactivated after graduation, this repository was migrated to my personal GitHub account:

https://github.com/ThiagoGoncos

This ensures long-term preservation of the project, commit history, and academic work completed during the degree program.