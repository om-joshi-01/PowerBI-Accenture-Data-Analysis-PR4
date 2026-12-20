

# 🟣 Accenture India – HR Analytics & Workforce Intelligence Dashboard

## 📌 Project Overview

This project is an end-to-end **HR Analytics dashboard built in Microsoft Power BI**, styled with a dark theme and purple accents inspired by Accenture's branding. It turns employee-level data into a five-page interactive report covering:

- Workforce size, structure and distribution
- Attrition and retention
- Compensation and salary patterns
- Performance, promotions and training
- A one-page executive summary for leadership

All data is as of **30 Apr 2025**, as shown on every dashboard page.

> **Note:** All numbers quoted in this README are **values displayed in the dashboard screenshots**. They are shown as examples of what the report presents and have not been independently verified as real business results.

---

## 🎯 Business Problem

HR leaders need a single, reliable view of their workforce to answer questions such as who is leaving, where, and why it matters; whether pay is balanced across roles and genders; and whether performance, promotions and training are healthy. Without a consolidated dashboard, this information sits in separate reports and is slow to analyse.

---

## 🚀 Project Objectives

- Analyse **workforce distribution** by department, location and gender.
- Monitor **attrition and retention** and highlight at-risk segments.
- Understand **compensation and salary distribution** across departments, job levels and gender.
- Track **performance ratings, promotions and training completion**.
- Provide an **executive summary** combining the most important HR KPIs.
- Enable **self-service exploration** through slicers and cross-filtering.

---

## ❓ Key Business Questions

| # | Question | Answered On |
|---|----------|-------------|
| 1 | How large is the workforce and how is it distributed? | Workforce Overview |
| 2 | What is the attrition rate and which departments and locations are most affected? | Attrition & Retention |
| 3 | How is salary distributed across departments, job levels and gender? | Compensation & Salary |
| 4 | How are employees performing, and who is being promoted? | Performance & Promotion |
| 5 | Is training being completed? | Performance & Promotion |
| 6 | How healthy is each department overall? | Executive Summary |

---

## 🛠️ Tools & Technologies

| Category | Tool |
|----------|------|
| Business Intelligence | Microsoft Power BI Desktop |
| Data Preparation | Power Query |
| Calculations | DAX |
| Visuals | KPI cards, bar/column charts, donut charts, treemaps, line/area charts, scatter plots, funnel, maps, tables/matrices |
| Source Data | *Dataset format and source to be confirmed (see [Technical Details to Confirm](#-technical-details-to-confirm))* |

---

## 🖼️ Dashboard Gallery

Click any image to open it in full size.

### 1️⃣ Workforce Overview

<p align="center">
  <a href="assets/dashboard/workforce-overview.png">
    <img src="assets/dashboard/workforce-overview.png" alt="Workforce Overview Dashboard" width="900">
  </a>
</p>

*Headcount, active employees, attrition, tenure and gender mix, with department, location and hiring-trend views.*

---

### 2️⃣ Attrition & Retention Analysis

<p align="center">
  <a href="assets/dashboard/attrition-retention.png">
    <img src="assets/dashboard/attrition-retention.png" alt="Attrition and Retention Analysis Dashboard" width="900">
  </a>
</p>

*Attrition and retention KPIs with breakdowns by department, gender and location, plus a high-risk segment treemap.*

---

### 3️⃣ Compensation & Salary Analytics

<p align="center">
  <a href="assets/dashboard/compensation-salary.png">
    <img src="assets/dashboard/compensation-salary.png" alt="Compensation and Salary Analytics Dashboard" width="900">
  </a>
</p>

*Payroll and salary KPIs, distribution by band, department, job level and gender, and salary versus experience.*

---

### 4️⃣ Performance & Promotion Analytics

<p align="center">
  <a href="assets/dashboard/performance-promotion.png">
    <img src="assets/dashboard/performance-promotion.png" alt="Performance and Promotion Analytics Dashboard" width="900">
  </a>
</p>

*Ratings, promotions, high performers and training completion, with a talent scorecard by department.*

---

### 5️⃣ Executive HR Summary

<p align="center">
  <a href="assets/dashboard/executive-summary.png">
    <img src="assets/dashboard/executive-summary.png" alt="Executive HR Summary Dashboard" width="900">
  </a>
</p>

*A leadership view combining headline KPIs, the employee lifecycle funnel, workforce cost, and a department health scorecard.*

---

## 📊 Dashboard Pages Explained

### 1. Workforce Overview
**Purpose:** Give a snapshot of the current workforce.

- **KPI cards:** Total Employee, Active Employee, Attrition Rate, Average Tenure, Gender Ratio
- **Visuals:** Employee Distribution by Department, Employee Distribution by Location (map), Workforce Composition (donut by gender), Hiring Trend (area chart by year)
- **Table:** Workforce Summary by Business Unit and Department (total employees, share of total, attrition rate, average salary, average experience)
- **Slicers:** Year, Quarter, DepartmentName, City, JobLevel, Gender

### 2. Attrition & Retention Analysis
**Purpose:** Understand who is leaving and where risk is concentrated.

- **KPI cards:** Total Attrition, Attrition Rate, Retention Rate, Salary Employee Count
- **Visuals:** Salary Employee by Gender, Attrition by Department, Workforce Composition, Attrition by Location (map), Hiring Trend, High Risk Employee Segment Analysis (treemap)
- **Table:** Workforce Summary by Business Unit and Department (total attrition and attrition rate)
- **Slicers:** Year, DepartmentName, Gender, LocationID

### 3. Compensation & Salary Analytics
**Purpose:** Examine pay levels and fairness across the organisation.

- **KPI cards:** Total Payroll, Average Salary (LPA), Highest Salary LPA, Median Salary LPA, Employees Covered
- **Visuals:** Salary Distribution (LPA bands), Average Salary by Department, Average Salary by JobLevel, Salary by Gender, Salary vs Experience (scatter), Attrition by Location (map)
- **Table:** Compensation Summary by Department and Job Level
- **Slicers:** DepartmentName, Gender, JobLevel, City

### 4. Performance & Promotion Analytics
**Purpose:** Track talent quality, growth and learning.

- **KPI cards:** Average Performance Rating, Promotion Rate, High Performers, Training Completion %
- **Visuals:** Performance Rating Distribution, Promotions by Department, Training Completion Analysis (Completed vs Not Completed), Performance by Location (map), Promotions Trend
- **Table:** Talent Scorecard (total employees, average rating, promotions by department)
- **Slicers:** City, DepartmentName, Gender, Training Status

### 5. Executive HR Summary
**Purpose:** One-page view for senior leadership.

- **KPI cards:** Total Employee, Attrition Rate, Average Salary (LPA), Promotion Rate, High Performers
- **Visuals:** Employee Lifecycle Funnel (Applied → Interviewed → Offered → Joined → Retained), Workforce Cost by Department (treemap), Attrition % vs Average Salary (scatter), Employee Distribution by Location (map)
- **Table:** Department Health Scorecard (attrition rate, average salary, average performance rating, promotion rate, training completion %, department health score) with conditional formatting

---

## 📈 Key KPIs

> Values below are **as displayed in the dashboard screenshots** (data as on 30 Apr 2025). They are not independently verified.

| KPI | Displayed Value | Page |
|-----|-----------------|------|
| Total Employees | 50K | Workforce Overview / Executive |
| Active Employees | 48K | Workforce Overview |
| Attrition Rate | 16.00% | All pages |
| Total Attrition | 8K | Attrition & Retention |
| Retention Rate | 84.00% | Attrition & Retention |
| Average Tenure | 10.26 | Workforce Overview |
| Gender Ratio | 61 : 39 | Workforce Overview |
| Total Payroll | 165bn | Compensation & Salary |
| Average Salary (LPA) | 31.45 | Compensation / Executive |
| Highest Salary | 5M | Compensation & Salary |
| Median Salary | 2.65M | Compensation & Salary |
| Average Performance Rating | 3.58 | Performance & Promotion |
| Promotion Rate | 26.81% | Performance / Executive |
| High Performers | 23K | Performance / Executive |
| Training Completion | 92.01% | Performance & Promotion |

---

## 🔧 Data Preparation & Transformation

The report is built on employee-level HR data prepared in **Power Query** before modeling. The general workflow for a project of this type is:

1. **Import** the source data into Power Query.
2. **Clean** the data: correct data types, handle blanks and duplicates, standardise text values (e.g. department and city names).
3. **Transform:** create supporting fields such as salary bands (e.g. "Below 20 LPA", "20-25 LPA" … as shown on the Salary Distribution chart), and date-based fields such as Year and Quarter.
4. **Load** the cleaned tables into the data model.

> ⚠️ The exact Power Query steps, source file names and applied transformations **need confirmation from the `.pbix` file** and are intentionally not listed here.

---

## 🧩 Data Modeling & Relationships

Fields visible on the dashboard slicers and visuals indicate that the model includes the following attributes: `Year`, `Quarter`, `DepartmentName`, `City`, `LocationID`, `JobLevel`, `Gender` and `Training Status`.

> ⚠️ **Table names, relationship keys, cardinality and filter direction need confirmation** from the Model view of the `.pbix` file. A relationship diagram can be added here as `assets/model/data-model.png`.

---

## 🧮 DAX Measures

The dashboard displays the following measures (names taken from the KPI cards and table headers):

| Measure (as shown) | Used On |
|--------------------|---------|
| Total Employee | Overview, Executive |
| Active Employee | Overview |
| Attrition Rate / Total Attrition | Overview, Attrition, Executive |
| Retention Rate | Attrition |
| Average Tenure | Overview |
| Gender Ratio | Overview |
| Total Payroll | Compensation |
| Average Salary (LPA) | Compensation, Executive |
| Highest Salary LPA / Median Salary LPA | Compensation |
| Average Performance Rating | Performance, Executive |
| Promotion Rate / Promotions by Department | Performance, Executive |
| High Performers | Performance, Executive |
| Training Completion % | Performance, Executive |
| Department Health Score | Executive |

> ⚠️ **The DAX formulas are not included** because they must be copied from the actual project file. Paste each verified formula here in the format below:
>
> ```DAX
> // Example format – replace with the real measure from the .pbix file
> Measure Name = <formula>
> ```

---

## 🎛️ Interactivity & Design Features

- **Page navigation** via the left sidebar (Workforce Overview, Attrition & Retention, Compensation Analytics, Performance & Promotion, Executive Summary)
- **Slicers** for year, quarter, department, city/location, job level, gender and training status
- **Clear Filters** button on every page
- **Cross-filtering** between visuals on a page
- **Map visuals** for location-based analysis
- **Conditional formatting** in the Department Health Scorecard
- **Consistent dark theme** with purple accents and branded sidebar
- **"Data as on" date stamp** on each page

---

## 💡 Key Business Insights

These observations describe **what the dashboards display**; they are not independently verified conclusions.

**Workforce**
- The workforce shows 50K employees, of which 48K are active, with a 61 : 39 gender ratio.
- The hiring trend chart shows a rise to a peak around 2024, followed by a decline by 2025.

**Attrition & Retention**
- The dashboard reports 8K total attrition, a 16.00% attrition rate and an 84.00% retention rate.
- The treemap and bar chart let HR compare attrition volume across departments such as SAP, PMO, Legal, Operations, Marketing, Technology and Strategy.

**Compensation**
- Average salary is shown as 31.45 LPA, with salary distribution by band, department, job level and gender available for comparison.
- Scatter and summary tables let HR check how salary relates to experience.

**Performance & Promotion**
- Average rating is 3.58, promotion rate is 26.81% and training completion is 92.01%.
- The rating distribution shows most employees clustered at ratings 3 and 4.

**Executive View**
- The lifecycle funnel shows the drop-off from Applied (275K) to Retained (25K).
- The Department Health Scorecard lets leadership compare departments across attrition, salary, rating, promotion and training in one table.

---

## ✅ Business Recommendations

Suggested ways HR management could use this dashboard:

1. **Monitor attrition** regularly by department and location to spot concentration of exits.
2. **Review high-risk segments** identified in the treemap and scorecards.
3. **Check pay equity** using salary by gender and job level views.
4. **Support workforce planning** using hiring trends and headcount distribution.
5. **Follow up on training** for employees who have not completed it.
6. **Review promotion patterns** across departments for consistency.

---

## 📁 Project Structure

> Suggested structure – adjust to match the actual repository.

```
Accenture-India-HR-Analytics/
│
├── assets/
│   └── dashboard/
│       ├── workforce-overview.png
│       ├── attrition-retention.png
│       ├── compensation-salary.png
│       ├── performance-promotion.png
│       └── executive-summary.png
│
├── data/                      # Dataset files (to be added)
├── Accenture_HR_Analytics.pbix  # Power BI report (file name to be confirmed)
└── README.md
```

---

## 🧭 How to Explore the Dashboard

1. Download or clone the repository.
2. Open the `.pbix` file in **Power BI Desktop**.
3. Use the **left sidebar** to switch between the five pages.
4. Apply **slicers** (department, city, gender, etc.) to filter any page.
5. Click a chart element to **cross-filter** other visuals.
6. Press **Clear Filters** to reset.

---

## 🏆 Skills Demonstrated

| Area | Skills |
|------|--------|
| Data Analysis | HR analytics, KPI design, trend and segment analysis |
| Power BI | Dashboard design, slicers, maps, matrices, conditional formatting, multi-page navigation |
| Data Preparation | Power Query cleaning and transformation |
| Data Modeling | Dimensional modeling, relationships |
| DAX | Measures for rates, averages, medians and scorecards |
| Business Understanding | Translating HR questions into metrics and visuals |
| Communication | Executive-ready storytelling and documentation |

---

## 🔮 Future Improvements

- Add **predictive attrition** analysis
- Include **month-wise trend** analysis and year-over-year comparisons
- Add **drill-through pages** for individual departments
- Add **tooltips and bookmarks** for guided storytelling
- Add **Row-Level Security (RLS)** for role-based access
- Publish to **Power BI Service** with scheduled refresh

---

## 🎬 Project Demonstration
  <a href="">
    <img src="https://img.shields.io/badge/🎬%20Project%20Video-success?style=for-the-badge">
  </a>
</p>

---
