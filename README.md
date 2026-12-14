# HR-Analytics-Dashboard-using-Tableau

This project is an interactive HR Analytics Dashboard created using Tableau to analyze employee headcount, attrition trends, age distribution, job satisfaction ratings, education fields, gender breakdown, and department-wise distribution.

## 👥 HR Analytics Dashboard – Tableau Project

### 📌 Project Overview

The **HR Analytics Dashboard** is a Tableau data analytics project designed to analyze workforce and attrition records and generate actionable human resource insights.

This dashboard provides a comprehensive view of total employees, attrition count and rate, active employees, average age, gender-based attrition, department-wise headcount and attrition, age group distribution, education field attrition, and job satisfaction ratings across job roles using KPI cards, bar/lollipop charts, pie/donut charts, age histograms, treemaps, and highlight tables.

The main objective of this project is to transform raw HR data into clear visual insights that help leadership and HR teams identify retention risks, high-attrition cohorts, and satisfaction patterns across roles.

### 🎯 Project Objectives

* Track overall workforce health using core KPIs: **Employee Count (1,470)**, **Attrition Count (237)**, **Attrition Rate (16.12%)**, **Active Employees (1,233)**, and **Avg. Age (37)**.
* Analyze **Department-wise Attrition** and **Department-wise Employee Count** across R&D, Sales, and HR.
* Evaluate **Attrition by Gender** overall and across **Different Age Groups** (Under 25, 25–34, 35–44, 45–54, Over 55).
* Examine **No. of Employee by Age Group** using an interactive **Bin Size** control (set to 2).
* Identify which **Education Fields** experience the highest attrition counts.
* Assess **Job Satisfaction Rating** (levels 1 to 4) across all **Job Roles** and support filtering by **Education**.

### 🛠️ Tools & Technologies Used

* Tableau Desktop / Tableau Public
* Calculated Fields & Dynamic Bins / Parameters
* Interactive Filters, Highlight Tables & Dashboard Actions
* KPI Cards, Pie/Donut Charts, Lollipop/Bar Charts, Histograms & Treemaps
* Data Cleaning & Data Preparation
* Exploratory Data Analysis (EDA) & Data Visualization

### 📊 Dashboard KPIs

The dashboard includes the following key performance indicators:

| KPI | Value |
| :--- | :--- |
| Employee Count | 1,470 |
| Attrition Count | 237 |
| Attrition Rate | 16.12% |
| Active Employees | 1,233 |
| Avg. Age | 37 |

### 📈 Dashboard Visualizations

The dashboard contains eight core analytical components plus an **Education** filter:

1. **Education Filter**: Dropdown filter (currently set to `(All)`) to slice dashboard metrics by education level.
2. **Attrition By Gender**: Compares attrition across **Male (150)** and **Female (87)**.
3. **Department wise Attrition**: Pie chart showing attrition distribution across **R&D (133 / 56.12%)**, **Sales (92 / 38.82%)**, and **HR (12 / 5.06%)**.
4. **No. of Employee by Age Group**: Histogram/bar chart with a dynamic **Bin Size** selector (set to `2`, ages 18 to 60) color-coded by employee count.
5. **Job Satisfaction Rating**: Highlight table showing employee counts across ratings `1` to `4` by **Job Role** (1,470 total).
6. **Education Field Wise Attrition**: Horizontal bar chart ranking attrition counts across **Life Sciences**, **Medical**, **Marketing**, **Technical Degree**, **Other**, and **Human Resources**.
7. **Attrition Rate by Gender for Different Age Group**: Donut charts across five age brackets (`Under 25`, `25 - 34`, `35 - 44`, `45 - 54`, `Over 55`) split by **Male** and **Female**.
8. **Department wise Employee count**: Treemap comparing headcount across **R&D (961)**, **Sales (446)**, and **HR**.

### 🔍 Key Insights

* Out of **1,470** total employees, **237** left the organization (**16.12%** attrition rate), leaving **1,233** active employees at an average age of **37**.
* **R&D** accounts for the largest share of attrition (**133 employees / 56.12%**), largely because it also holds the largest workforce (**961 employees**).
* **Sales** shows a disproportionately high attrition share (**92 employees / 38.82%**) relative to its headcount (**446 employees**), warranting closer retention focus.
* **HR** has the smallest footprint and lowest attrition count (**12 employees / 5.06%**).
* **Male** employees account for more attrition (**150**) than **Female** employees (**87**), consistent with a higher male share in the workforce.
* The **25–34** age bracket records the highest attrition volume (**112 total**: **69 Male / 29.11%** and **43 Female / 18.14%**), while **Under 25** shows a notable share relative to its size (**38 total**: **20 Male / 8.44%** and **18 Female / 7.59%**).
* Age distribution peaks around **age 34 (155 employees)** and **ages 28–30 (116–129 employees)** before tapering off in older age bins.
* **Life Sciences (89)** and **Medical (63)** record the highest attrition counts by education field, followed by **Marketing (35)** and **Technical Degree (32)**.
* Across job roles, **Sales Executive (326)**, **Research Scientist (292)**, and **Laboratory Technician (259)** have the largest headcounts—and also the highest counts of low satisfaction ratings (`1` and `2`), with **Sales Executive** recording **69** rating-1 responses and **54** rating-2 responses.

### 📂 Project Files

* `HR Analytics Dashboard.twbx` – Tableau Packaged Workbook containing the dataset, calculated fields, worksheets, and interactive dashboard.
* `HR_Analytics_Data.csv` – Source HR dataset containing employee demographics, job roles, satisfaction ratings, and attrition status.
* `HR Analytics Dashboard.png` – Snapshot image of the completed Tableau dashboard.
* `README.md` – Documentation covering project overview, objectives, KPIs, visuals, insights, dataset columns, and usage instructions.

### 🗂️ Dataset Columns

*Note: Below are the core fields supporting the metrics and views displayed on the dashboard.*

| Column Name | Description |
| :--- | :--- |
| `EmployeeNumber` / `Employee_ID` | Unique identifier for each employee record (1,470 total) |
| `Attrition` | Employee turnover indicator (`Yes` / `No`, used to calculate Attrition Count and 16.12% rate) |
| `Age` | Age of the employee (used for Avg. Age of 37 and age bins from 18 to 60) |
| `Gender` | Employee gender (`Male` / `Female`) |
| `Department` | Organizational department (`R&D`, `Sales`, `Human Resources`) |
| `JobRole` | Specific role within the department (e.g., Sales Executive, Research Scientist, Laboratory Technician) |
| `Education` | Education level filter dimension |
| `EducationField` | Academic field of study (e.g., Life Sciences, Medical, Marketing, Technical Degree, Human Resources) |
| `JobSatisfaction` | Employee job satisfaction score (`1` = Low through `4` = Very High) |

### 💡 Skills Demonstrated

* Data Cleaning and Data Transformation
* Exploratory Data Analysis (EDA)
* HR & Workforce Attrition Analytics
* Dynamic Binning, KPIs & Calculated Fields in Tableau
* Interactive Dashboard & Highlight Table Design
* Insight Generation & Executive Storytelling

### 🚀 How to Use This Project

1. Download or clone this repository to your local machine.
2. Open `HR Analytics Dashboard.twbx` in **Tableau Desktop** or **Tableau Public** (or view the published report / dashboard image).
3. Use the **Education** dropdown filter and **Bin Size** control to explore specific segments dynamically.
4. Click or hover over departments, age groups, education fields, and job roles to cross-examine attrition and satisfaction patterns.

### 🧑‍💻 Author

**Rupali Birajdar**  
Aspiring Data Analyst | Tableau | Power BI | Excel | SQL | Python
