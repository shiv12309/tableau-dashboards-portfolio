# Tableau Dashboards Portfolio

End-to-end business intelligence and data visualization workbooks built in **Tableau** across HR Analytics and related business domains. Because GitHub cannot preview `.twbx` files directly, this `README.md` summarizes each workbook, links to the downloadable files in this repository, and highlights key analytical techniques.

## Dashboards Included

| # | Dashboard / Workbook | Focus Area | Workbook File | Live Tableau Public Link |
| :--- | :--- | :--- | :--- | :--- |
| 1 | [**Attribution & Retention**](#1-attribution--retention) | Employee attrition trends, turnover drivers, and retention cohorts | [`Attribution and retention.twbx`](Attribution%20and%20retention.twbx) | [View on Tableau Public](#) |
| 2 | [**Compensation & Payroll**](#2-compensation--payroll) | Salary structures, pay equity/distribution, and payroll cost breakdown | [`Compensation and payroll.twbx`](Compensation%20and%20payroll.twbx) | [View on Tableau Public](#) |
| 3 | [**Engagement & Attendance**](#3-engagement--attendance) | Monthly attendance patterns, absence/leave tracking, and engagement metrics | [`Engagement and Attendance.twbx`](Engagement%20and%20Attendance.twbx) | [View on Tableau Public](#) |
| 4 | [**Performance & L&D**](#4-performance--ld) | Employee performance ratings, training programs, and learning completion | [`Performance%20%26%20L%26D.twbx`](Performance%20%26%20L%26D.twbx) | [View on Tableau Public](#) |
| 5 | [**Talent Acquisition**](#5-talent-acquisition) | Hiring funnel, candidate pipeline, and recruitment KPIs | [`Talent Acquisition.twbx`](Talent%20Acquisition.twbx) | [View on Tableau Public](#) |
| 6 | [**Workforce**](#6-workforce) | Headcount overview, department/location/designation breakdown, and demographics | [`workforce.twbx`](workforce.twbx) | [View on Tableau Public](#) |

## Dataset & Data Model

Supporting source tables and reference sheets (such as dimension tables like `Dim_Date`, `Dim_Department`, `Dim_Designation`, `Dim_LeaveType`, `Dim_Location`, `Dim_TrainingProgram`, candidate/attendance/payroll/review data, and the HR KPI/data model guide) are organized inside the [`dataset/`](dataset/) folder.

## Key Techniques & Analytical Approach

- **Data Modeling & Dimensional Structure:** Connected fact tables with dimension lookup tables to keep filtering and aggregations consistent across views.
- **Calculated Fields & LODs:** Used calculated metrics, `FIXED`/`INCLUDE` Level of Detail expressions where needed, and dynamic filters/parameters to compare segments clearly.
- **Executive Storytelling:** Structured views around clear KPIs, trend comparisons, and drill-down breakdowns for decision-makers.

## Dashboard Walkthroughs & Key Takeaways

### 1. Attribution & Retention
<img width="1871" height="888" alt="Attribution and Retention Dashboard" src="https://github.com/user-attachments/assets/9ba2857d-e7dc-4ddf-a1a7-b3bc7c48e7d7" />

- **[Add takeaway 1]:** e.g., Highlighted which departments or tenures show the highest turnover.
- **[Add takeaway 2]:** e.g., Identified where retention interventions have the biggest impact.
- **Download:** [`Attribution and retention.twbx`](Attribution%20and%20retention.twbx) · [Back to table](#dashboards-included)

### 2. Compensation & Payroll
<img width="1880" height="900" alt="Compensation and Payroll Dashboard" src="https://github.com/user-attachments/assets/156616c2-2016-4036-8e58-59deca73f882" />

- **[Add takeaway 1]:** e.g., Mapped salary bands and pay equity gaps across levels.
- **[Add takeaway 2]:** e.g., Broke down fixed vs. variable payroll costs by department.
- **Download:** [`Compensation and payroll.twbx`](Compensation%20and%20payroll.twbx) · [Back to table](#dashboards-included)

### 3. Engagement & Attendance
<img width="1647" height="898" alt="Engagement and Attendance Dashboard" src="https://github.com/user-attachments/assets/6ae09163-97d5-49d8-9ab3-c4178ebd41e4" />

- **[Add takeaway 1]:** e.g., Surfaced seasonal spikes in absenteeism and leave utilization.
- **[Add takeaway 2]:** e.g., Tracked engagement scores alongside attendance consistency.
- **Download:** [`Engagement and Attendance.twbx`](Engagement%20and%20Attendance.twbx) · [Back to table](#dashboards-included)

### 4. Performance & L&D
<img width="1653" height="911" alt="Performance and L&D Dashboard" src="https://github.com/user-attachments/assets/794ecb77-0869-42dc-93b4-3a2da0b37ba6" />

- **[Add takeaway 1]:** e.g., Compared rating distributions against completed training programs.
- **[Add takeaway 2]:** e.g., Flagged skill gaps where L&D enrollment lagged.
- **Download:** [`Performance%20%26%20L%26D.twbx`](Performance%20%26%20L%26D.twbx) · [Back to table](#dashboards-included)

### 5. Talent Acquisition
<img width="1650" height="905" alt="Talent Acquisition Dashboard" src="https://github.com/user-attachments/assets/9fb7bc18-f425-4daf-8706-ed4d44c060fc" />

- **[Add takeaway 1]:** e.g., Pinpointed stage-to-stage drop-offs in the hiring funnel.
- **[Add takeaway 2]:** e.g., Tracked time-to-hire and source quality across open roles.
- **Download:** [`Talent Acquisition.twbx`](Talent%20Acquisition.twbx) · [Back to table](#dashboards-included)

### 6. Workforce
<img width="1651" height="905" alt="Workforce Dashboard" src="https://github.com/user-attachments/assets/b97a0b6f-c6c5-4232-ad93-e26a575c1f8d" />

- **[Add takeaway 1]:** e.g., Summarized total headcount concentration by location and designation.
- **[Add takeaway 2]:** e.g., Highlighted demographic and tenure balance across hubs.
- **Download:** [`workforce.twbx`](workforce.twbx) · [Back to table](#dashboards-included)

## How to Open the Workbooks

1. Click any `.twbx` file in the table above (or in the repository file list) and select **Download** / **View raw** to save it locally.
2. Open the `.twbx` file in **Tableau Desktop** or **Tableau Public Desktop** (packaged `.twbx` workbooks include the embedded data extract), or open the live **Tableau Public** link in your browser.
