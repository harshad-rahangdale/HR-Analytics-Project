# HR Analytics Dashboard 📊

## Project Overview

HR Analytics Dashboard is a data analysis project designed to analyze employee data and generate meaningful HR insights. The project focuses on understanding workforce demographics, employee distribution, hiring trends, and organizational patterns using Python, SQL, and Power BI.

The goal of this project is to transform raw HR data into actionable insights through data cleaning, analysis, visualization, and interactive dashboards.

---

## Project Objectives

- Analyze employee demographics and workforce distribution
- Identify hiring trends over time
- Understand department-wise employee count
- Analyze employee age and gender distribution
- Create an interactive HR dashboard for decision-making
- Generate business insights from employee data

---

## Tools & Technologies Used

### Programming & Data Analysis
- Python
- Pandas
- NumPy
- Jupyter Notebook

### Database
- SQL
- Data querying and analysis

### Data Visualization
- Power BI
- Interactive dashboards
- KPI analysis

### Development Environment
- VS Code
- Anaconda Environment
- Git & GitHub

---

## Project Workflow

### 1. Data Collection
Collected raw HR employee dataset containing employee details such as:

- Employee ID
- Name
- Age
- Gender
- Department
- Job Title
- Location
- Hire Date
- Birth Date

---

### 2. Data Cleaning Using Python

Performed data preprocessing tasks:

- Removed unnecessary columns
- Handled missing values
- Converted date columns into proper datetime format
- Changed data types
- Checked duplicate records
- Created clean dataset for analysis

---

### 3. Data Analysis Using SQL

Performed SQL analysis to answer business questions:

- Total number of employees
- Department-wise employee distribution
- Gender distribution
- Location-based workforce analysis
- Hiring trends
- Employee demographic analysis

---

### 4. Power BI Dashboard

Created an interactive dashboard including:

### Key Performance Indicators (KPIs)

- Total Employees
- Average Employee Age
- Total Departments
- Total Job Roles

### Visualizations

- Employee count by department
- Gender distribution
- Age distribution
- Hiring trends over years
- Location analysis
- Job title analysis

---

## Dashboard Preview

(Add your Power BI dashboard screenshot here)

Example:

![HR Dashboard](Images/dashboard.png)

---

## Project Structure

```
HR-Analytics-Dashboard/
│
├── Data/
│   ├── raw_hr_data.csv          # Original dataset
│   └── cleaned_hr_data.csv      # Dataset after Python cleaning
│
├── Notebooks/
│   └── data_cleaning.ipynb      # Python data cleaning & preprocessing
│
├── SQL/
│   └── hr_analysis_queries.sql  # SQL queries for business questions
│
├── PowerBI/
│   └── HR_Dashboard.pbix        # Interactive Power BI dashboard
│
├── Images/
│   └── dashboard.png            # Dashboard screenshot
│
└── README.md
```

> Adjust file and folder names to match your repository.

---

## How to Run This Project

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/HR-Analytics-Dashboard.git
   cd HR-Analytics-Dashboard
   ```

2. **Set up the Python environment**
   ```bash
   pip install pandas numpy jupyter
   ```

3. **Clean the data** – open `Notebooks/data_cleaning.ipynb` in Jupyter or VS Code and run all cells to generate the cleaned dataset.

4. **Run the SQL analysis** – import the cleaned dataset into your database (MySQL / SQL Server / PostgreSQL) and run the queries in `SQL/hr_analysis_queries.sql`.

5. **Explore the dashboard** – open `PowerBI/HR_Dashboard.pbix` in Power BI Desktop and refresh the data source if needed.

---

## Key Insights

(Fill in after finalizing your analysis. Examples of what to include:)

- Which department has the largest headcount
- Gender split across the organization and within departments
- Years with the highest and lowest hiring
- Age groups that make up most of the workforce
- Locations with the largest employee concentration

---

## Future Improvements

- Add attrition and termination analysis
- Include salary and performance data
- Add predictive analysis for employee turnover
- Automate data refresh with a scheduled pipeline
