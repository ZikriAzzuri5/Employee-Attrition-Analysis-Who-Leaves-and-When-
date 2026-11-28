# Employee Attrition Analysis: Who Leaves, and When?

An analysis of an HR dataset to find which employees are most likely to leave, with a Looker Studio (Data Studio) dashboard and a Python notebook.

**Dashboard:** [https://datastudio.google.com/reporting/ee061cde-5840-4a69-8d6f-8e4fd7c8e7df]
**Notebook:** [`employee-attrition-analysis.ipynb`](employee-attrition-analysis.ipynb)

## Dataset

- Source: Kaggle, *HR Analytics and Job Prediction* (`HR_comma_sep.csv`).
- 14,999 rows, 10 columns: `satisfaction_level`, `last_evaluation`, `number_project`, `average_montly_hours`, `time_spend_company`, `Work_accident`, `left`, `promotion_last_5years`, `Department`, `salary`.
- One row per employee record. There is no employee ID.
- `left = 1` means the employee left.

**Cleaning decision.** 3,008 rows (about 20%) were exact duplicates and were removed, leaving 11,991 rows. With no employee ID this cannot be proven, so it rests on evidence: identical rows sit at fixed distances in the table (for example rows 30, 12030 and 14241), which looks like a block of rows copied again, and the inspected duplicates were all leavers. The decision matters: the attrition rate is 23.8% with duplicates and **16.6%** without.

## Business questions

1. How serious is attrition overall, and which departments are most affected?
2. Among number of projects, tenure and satisfaction, which factor best separates employees who left from those who stayed, and does department play a role?
3. Which groups of employees are most at risk of leaving, and what actions are worth testing for each group?

## Key findings

1. **Overall attrition is 16.6%, and departments barely differ** (11.9% to 18.8%). Department is not the main differentiator.
2. **Workload and tenure separate leavers from stayers most.**
   - Number of projects: 1% at 3 projects, but 54% at 2 projects, 45% at 6 projects and 100% at 7 projects (n = 145). Risk sits at both ends.
   - Tenure: resignation peaks in year 5 (45%), almost 3 times the average.
   - Satisfaction differs most between leavers (0.44) and stayers (0.67). Average evaluation is nearly identical, because leavers include low performers (2 projects) and high performers (4 to 7 projects).
   - Salary matters less: 20.5% (low), 14.6% (medium), 4.8% (high).
3. **Resignations cluster at three points:**

| Group | Tenure | Resignation rate | Employees |
|---|---|---|---|
| 2 projects | year 3 | 74% | 1,129 |
| 6 to 7 projects | year 4 | 75% to 100% | 414 and 120 |
| 4 to 5 projects | year 5 | 49% to 62% | 326 and 385 |

4. **Promotion:** of 711 high performers (4 to 5 projects) in year 5, 706 had not been promoted. Only 5 were promoted, too few to test whether promotion affects resignation.

## Hypotheses worth testing (not proven causes)

- 6 to 7 projects: redistribute workload before year 4.
- 2 projects: review role fit around year 3.
- 4 to 5 projects: review promotion and pay paths before year 5.

## Limitations

- Observational data: it shows relationships, not cause and effect.
- No reason for leaving, so resignations and dismissals cannot be separated.
- Small groups: 7 projects (n = 145), tenure of 7+ years (n = 282, likely a filtered group, so 0% is not proof of loyalty), promoted high performers in year 5 (n = 5).
- In the dashboard heatmap, cells with fewer than 30 employees are hidden.

## Repository contents

| File | Description |
|---|---|
| `employee-attrition-analysis.ipynb` | Cleaning, analysis and answers to the three questions |
| `hr_clean.csv` | Cleaned data (duplicates removed), source of the dashboard. Created by the notebook |
| `dashboard.pdf` | PDF export of the dashboard (backup if the link is unavailable) |

## Tools

Python (pandas, matplotlib), Google Sheets, Looker Studio.
