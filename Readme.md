# HR Analytics & Employee Attrition Dashboard

An interactive Power BI dashboard analyzing workforce demographics, compensation trends, overtime impact, and employee turnover across a dataset of **10,000 employees**.

![Dashboard Preview](./HR%20Analyst%20Inventory%20Dashboard.png)

---

## Key Performance Indicators (KPIs)

| Metric | Value | Description |
| :--- | :--- | :--- |
| **Total Employees** | `10,000` | Total active and attrited employee records analyzed |
| **Attrition Count** | `1,603` | Total number of employees who left the organization |
| **Attrition Rate** | `16.03%` (`0.16`) | Overall percentage of workforce turnover |
| **Average Monthly Income** | `113.92K` | Mean monthly compensation across all job roles |

---

## Dashboard Features & Visual Breakdown

### 1. Interactive Slicers
* **Department:** Filter metrics across Finance, Human Resources, Operations, Sales, Research & Development, and IT & Engineering.
* **Location:** Segment workforce and attrition figures by office location.
* **Gender:** Analyze demographic splits across the organization.
* **OverTime:** Isolate the impact of overtime (`Yes` / `No`) on employee retention.

### 2. Core Visualizations
* **KPI Cards & Gauges:** Top-level summary cards alongside radial gauge charts tracking **Attrition Count** (`0` to `3,206` scale) and **Attrition Rate** (`0.00` to `0.32` scale).
* **Attrition Count by Salary & Overtime (Stacked Column Chart):**
  * **Medium (`55K–110K`):** Highest total attrition (`733` employees — `391` No OverTime, `342` Yes OverTime).
  * **High (`>110K`):** Second-highest attrition (`661` employees — `336` No OverTime, `325` Yes OverTime).
  * **Low (`<55K`):** Lowest attrition (`209` employees — `118` No OverTime, `91` Yes OverTime).
* **Total Employees by Attrition (Donut Chart):** Highlights retention (`8,397` / `83.97%` Retained vs. `1,603` / `16.03%` Attrited).
* **Average Monthly Income by Quarter (Area/Line Chart):** Tracks quarterly compensation fluctuations:
  * **Qtr 1:** `113,915`
  * **Qtr 2:** `114,373` *(Peak)*
  * **Qtr 3:** `113,133` *(Dip)*
  * **Qtr 4:** `114,256`
* **Departmental Attrition Rate Breakdown (Column Chart):** Compares turnover rates across departments:
  * **Finance:** `16.7%` (`0.167`)
  * **Human Resources:** `16.6%` (`0.166`)
  * **Operations:** `16.1%` (`0.161`)
  * **Sales:** `16.0%` (`0.160`)
  * **Research & Development:** `15.9%` (`0.159`)
  * **IT & Engineering:** `15.8%` (`0.158`)
* **Employee Attrition & Income by Job Role (Matrix/Table):** Granular breakdown displaying `Job_Role`, `Sum of Age`, `Sum of Job_Satisfaction`, `Attrition_Count`, `Attrition_Rate`, and `Average_monthly_Income` with conditional formatting across roles such as *Laboratory Technician*, *Sales Representative*, *Sales Executive*, *Research Scientist*, *R&D Manager*, *Regional Sales Manager*, *DevOps Engineer*, *Tech Lead*, and *Data Analyst*.

---

## Key Insights

* **Compensation & Turnover:** Employees in the **Medium (`55K–110K`)** and **High (`>110K`)** salary brackets account for over **87%** of total attrition, indicating that mid-to-senior-level retention requires targeted intervention beyond base pay.
* **Overtime Pressure:** Nearly **47%** (`758` of `1,603`) of all attrited employees worked overtime, showing a strong correlation between workload and turnover across all salary tiers.
* **High-Risk Roles:** **Sales Representatives** experience the highest role-specific attrition rate at **18%** (`148` exits), followed closely by **Research Scientists** (`17%`, `141` exits) and **DevOps Engineers** (`17%`, `89` exits).
* **Departmental Hotspots:** **Finance** (`16.7%`) and **Human Resources** (`16.6%`) lead departmental turnover, slightly outpacing the company-wide average of `16.03%`.

---

## Data Source & Project Structure

* **Primary Dataset:** `HR_Analytics_10000.xlsx` (`10,000` employee records)
* **Tools Used:** Microsoft Power BI Desktop, Power Query, DAX

```text
├── HR Analytics & Employee Attrition.pbix   # Main Power BI report file
├── HR_Analytics_10000.xlsx                  # Source HR dataset (10,000 rows)
├── HR Analyst Inventory Dashboard.png       # Dashboard screenshot preview
└── README.md                                # Project documentation 