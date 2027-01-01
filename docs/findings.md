# Hospital Readmission Analysis – Key Findings

## 1. Dataset Overview
- Total encounters: 101,766
- Total columns: 50
- Dataset: Diabetes 130-US Hospitals for Years 1999–2008
- Source: UCI Machine Learning Repository

## 2. Data Validation
- No duplicate encounter IDs were found.
- Multiple encounters can belong to the same patient.
- 16,773 patients had more than one recorded encounter.

## 3. Readmission Distribution
- No recorded readmission (`NO`): 53.91%
- Readmitted after 30 days (`>30`): 34.93%
- Readmitted within 30 days (`<30`): 11.16%

## 4. Age Group Analysis
- The 70–80 age group had the highest number of encounters (25.62%).
- The 0–10 age group had the lowest number of encounters (0.16%).
- Encounters were concentrated among older age groups.

## 5. Gender Analysis
- Female 30-day readmission rate: 11.25%
- Male 30-day readmission rate: 11.06%
- The difference was small (0.19 percentage points).

## 6. Previous Inpatient Visits
- Patients with no previous inpatient visits had an 8.44% 30-day readmission rate.
- The rate generally increased with the number of previous inpatient visits.
- Groups with very few encounters showed some fluctuations.

## 7. Diabetes Medication Changes
- Medication changed (`Ch`): 11.82% readmitted within 30 days.
- No medication change (`No`): 10.59% readmitted within 30 days.
- The difference was 1.23 percentage points.

## 8. Most Common Primary Diagnosis Codes
The most frequent primary diagnosis codes were:
1. 428 – 6,862 encounters
2. 414 – 6,581 encounters
3. 786 – 4,016 encounters
4. 410 – 3,614 encounters
5. 486 – 3,508 encounters

## 9. Number of Procedures
- The highest 30-day readmission rate was observed among encounters with one procedure (12.21%).
- The lowest rate was observed among encounters with five procedures (9.42%).
- No consistent increasing or decreasing pattern was observed.

## 10. Glucose Test Results
- `>300`: 14.32% readmitted within 30 days.
- `>200`: 12.46%.
- `Norm`: 11.36%.
- `None`: 11.09%.
- The highest rate was observed in the `>300` category.

## 11. HbA1c Test Results
- `None`: 11.42% readmitted within 30 days.
- `>7`: 10.05%.
- `>8`: 9.87%.
- `Norm`: 9.66%.
- No clear increasing trend was observed across the recorded categories.

## 12. Limitations
- The dataset contains historical hospital records from 1999–2008.
- Some fields contain missing or unknown values.
- Observed relationships do not establish causation.
- Findings describe recorded encounters, not necessarily individual patients' overall health outcomes.
- Some categories contain relatively few encounters, so their percentages may fluctuate.


## 13. Python Exploratory Data Analysis (EDA)

### Dataset Inspection
- Successfully loaded 101,766 encounters and 50 columns into Pandas.
- All columns were initially stored as strings.
- No actual null values were detected using `isnull()`.
- Missing values were represented using `?`.

### Missing Value Analysis
- Weight had the highest missing percentage (96.86%).
- Medical specialty had 49.08% missing values.
- Payer code had 39.56% missing values.
- Race had 2.23% missing values.

### Age Distribution
- The 70–80 age group had the highest number of encounters.
- The 0–10 age group had the lowest number of encounters.

### Hospital Stay Duration
- Average hospital stay: 4.40 days.
- Median hospital stay: 4 days.
- Minimum stay: 1 day.
- Maximum stay: 14 days.

### Visualizations Created
1. Missing values by column.
2. Hospital readmission distribution.
3. Hospital encounters by age group.
4. Distribution of hospital stay duration.
5. 30-day readmission rate by hospital stay duration.
---

*Note: These findings are descriptive and are based on the SQL queries performed during the initial analysis.*