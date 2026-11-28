# HR-Operation-Analytics-
HR Operations / Attrition Analytics
This project analyzes employee attrition (turnover) for an HR/Operations team using:

- **Excel** for KPIs, pivot tables, and an interactive dashboard  
- **MySQL** for SQL-based analysis  
- **BA-style documentation** of findings and recommendations  
The dataset is the well-known IBM HR Analytics Employee Attrition dataset (publicly available).

🎯 Business Question
The company is experiencing high employee attrition and wants to understand:
Which departments and roles are losing people the fastest?
Which age and tenure segments are at the highest risk?
What actions HR can take to reduce attrition?
📂 Project Structure
HR Operations analytics/
├── data/
│   └── hr_attrition_raw.csv                                                       # Original HR attrition dataset
│
├── excel/
│   ├── hr_attrition.xlsx                                                          # Working file with pivots & helper columns
│   │
│   └── hr_attrition_dashboard.xlsx                                                # Final dashboard (clean presentation)
├── docs/
│   └── ba_report.md                                                               # Business Analyst style report
│
└── sql/
     └── hr_attrition_mysql.sql                                                    # MySQL queries used for analysis
📊 Excel Analysis & Dashboard
Steps in Excel:

Loaded the raw CSV and saved it as "hr_attrition.xlsx".
Created helper fields:
AgeBand (groups ages into <25, 25–34, 35–44, 45–54, 55+)
AttritionFlag (1 if Attrition = "Yes", else 0)
Built PivotTables to analyze attrition:
By Department
By Job Role
By Age Band
By YearsAtCompany
Built an interactive dashboard in hr_attrition_dashboard.xlsx with:
KPIs:
Total Employees
Attrition Count
Attrition Rate (%)
Charts:
Attrition by Department (bar chart)
Attrition by Age Band (column chart)
Attrition by Years at Company (line chart)
Slicers for:
Department
Gender
Marital Status
To view the dashboard, open "excel/hr_attrition_dashboard.xlsx" and go to the Dashboard sheet.

HR Attrition Dashboard
