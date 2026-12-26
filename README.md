# HR-Workforce-Analytics
HR Workforce Analytics using SQL, MySQL, Excel, and Power BI.
# HR Workforce Analytics | SQL, Excel & Power BI

Analysis of 22,214 employee records to understand workforce composition, hiring trends and location distribution. Capstone project for the DataMites Certified Data Analyst course.

## Overview

Employee data was reviewed in Excel, validated with SQL in MySQL and visualised in Power BI. The dashboard brings key HR metrics into one interactive view to support workforce planning.

| Employees | Average Age | Age Range | Departments | Job Titles | Cities | States |
|---:|---:|---:|---:|---:|---:|---:|
| 22,214 | 38.43 | 20–57 | 13 | 185 | 77 | 7 |

## Objectives

- Understand overall workforce composition.
- Analyse distribution by department, age, gender and race.
- Examine employee distribution by city, state and work location.
- Identify hiring patterns over time.
- Build an interactive dashboard for HR decision-making.

## Dataset

Employee-level HR data covering hire years 2000–2020. Attributes include:

- **Identifiers:** Employee ID, first name, last name
- **Demographics:** Gender, age, race
- **Employment:** Department, job title, hire date
- **Location:** Work location, city, state

Individual employee records are not displayed in the presentation or dashboard images.

## Tools

| Tool | Use |
|---|---|
| Excel | Initial data review and column understanding |
| SQL (MySQL) | Data storage, validation and exploration |
| Power BI | KPI cards, charts, slicers and dashboard design |

## Methodology

1. Reviewed the dataset in Excel.
2. Imported the data into MySQL.
3. Checked missing values, duplicates, data types and consistency using SQL, including `SELECT`, `COUNT`, `DISTINCT`, `GROUP BY` and `ORDER BY`.
4. Imported the validated data into Power BI and assigned data types.
5. Created KPIs and interactive visualisations.

## Dashboard

### Workforce Overview

Employee count, average age, hiring trend, job titles, departments, gender, race, state and work location, with slicers including department, gender, year and state.

![HR Workforce Analytics Dashboard](Dashboard/HR-Analytics-Dashboard1.jpg)

### Detailed Analysis

Age range, organisational counts, age distribution, department distribution and employees by city.

![HR Detailed Analysis Dashboard](Dashboard/HR-Analytics-Dashboard2.jpg)

## Key Insights

**Departments**
- Engineering is the largest department with 6,690 employees (30.1%).
- Accounting follows with 3,330 employees (15.0%).

**Gender**

| Gender | Employees | Share |
|---|---:|---:|
| Male | 11,290 | 50.81% |
| Female | 10,320 | 46.46% |
| Non-Conforming | 610 | 2.72% |

**Work Location**

| Location | Employees | Share |
|---|---:|---:|
| Headquarters | 16,720 | 75.25% |
| Remote | 5,500 | 24.75% |

**Hiring**
- Hiring peaked at 1,147 in 2018.
- The dashboard shows 220 hires in 2000 and 1,012 in 2020.

## Recommendations

- **Succession Planning:** Review retention and succession coverage in Engineering.
- **Representation:** Monitor gender and race distribution across departments and roles.
- **Remote Work:** Review policies and support for remote employees.
- **Hiring:** Investigate what drove the change in intake between 2018 and 2020.
- **Career Paths:** Review the 185 job titles for overlap and clarity.

## Learning Outcomes

- Validating employee data with SQL.
- Building KPI cards, charts and slicers in Power BI.
- Translating workforce data into HR insights.
- Protecting personal information when sharing analytical work.

## Future Scope (Proposed)

- Attrition and retention analysis, if exit data becomes available.
- Hiring trends by department and location.
- Deeper age and diversity analysis across job roles.
- Workforce demand forecasting.

## Repository Structure

```text
HR-Workforce-Analytics/
├── Dashboard/
│   ├── HR-Analytics-Dashboard1.jpg
│   ├── HR-Analytics-Dashboard2.jpg
│   └── README.md
├── HR-Workforce-Analytics-Presentation-Final.pptx
├── HR-analytics_report.docx
└── README.md
```

**Project Files:** [Presentation](HR-Workforce-Analytics-Presentation-Final.pptx) · [Report](HR-analytics_report.docx)

---

**Author:** Syed Rizwana
