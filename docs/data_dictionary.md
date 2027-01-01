# Hospital Readmission Analysis – Data Dictionary

## Dataset Overview

**Dataset:** Diabetes 130-US Hospitals for Years 1999–2008

**Source:** UCI Machine Learning Repository

**Records:** 101,766 hospital encounters

**Columns:** 50

**Description:** This dataset contains hospital encounter records of diabetic patients, including demographic information, diagnoses, treatments, medications, hospital stay details and readmission status.

## Column Definitions

| Column Name | Type | Meaning | Notes |
| --- | --- | --- | --- |
| encounter\_id | ID | Unique identifier for a hospital encounter | Encounter-level identifier |
| patient\_nbr | ID | Unique identifier for a patient | Can repeat across encounters |
| race | Category | Recorded race of the patient | Check missing values |
| gender | Category | Recorded gender of the patient | Includes unknown/invalid |
| age | Category | Patient's age group | Recorded in 10-year intervals |
| weight | Category | Patient's weight in pounds | Check missingness |
| admission\_type\_id | ID | Code representing admission type | Refer to admission\_type lookup |
| discharge\_disposition\_id | ID | Code representing discharge destination | Refer to discharge\_disposition lookup |
| admission\_source\_id | ID | Code representing admission source | Refer to admission\_source lookup |
| time\_in\_hospital | Number | Number of days spent in hospital | Encounter-level duration |
| payer_code | Category | Code representing the patient's healthcare payer | Check missing values |
| medical_specialty | Category | Medical specialty of the admitting physician | Check missing values |
| num_lab_procedures | Number | Number of laboratory procedures performed | Encounter-level count |
| num_procedures | Number | Number of non-laboratory procedures performed | Encounter-level count |
| num_medications | Number | Number of distinct medications administered | Encounter-level count |
| number_outpatient | Number | Number of outpatient visits in the previous year | Patient history |
| number_emergency | Number | Number of emergency visits in the previous year | Patient history |
| number_inpatient | Number | Number of inpatient visits in the previous year | Patient history |
| diag_1 | Category | Primary diagnosis code | ICD-9-CM code |
| diag_2 | Category | Secondary diagnosis code | ICD-9-CM code |
| diag_3 | Category | Additional secondary diagnosis code | ICD-9-CM code |
| number_diagnoses | Number | Total number of diagnoses recorded | Encounter-level count |
| max_glu_serum | Category | Highest glucose serum test result | Includes categories such as Norm, >200, >300 and None |
| a1cresult | Category | HbA1c test result | Includes categories such as Norm, >7, >8 and None |
| metformin | Category | Recorded status of metformin medication | No, Steady, Up or Down |
| repaglinide | Category | Recorded status of repaglinide medication | No, Steady, Up or Down |
| nateglinide | Category | Recorded status of nateglinide medication | No, Steady, Up or Down |
| chlorpropamide | Category | Recorded status of chlorpropamide medication | No, Steady, Up or Down |
| glimepiride | Category | Recorded status of glimepiride medication | No, Steady, Up or Down |
| acetohexamide | Category | Recorded status of acetohexamide medication | No, Steady, Up or Down |
| glipizide | Category | Recorded status of glipizide medication | No, Steady, Up or Down |
| glyburide | Category | Recorded status of glyburide medication | No, Steady, Up or Down |
| tolbutamide | Category | Recorded status of tolbutamide medication | No, Steady, Up or Down |
| pioglitazone | Category | Recorded status of pioglitazone medication | No, Steady, Up or Down |
| rosiglitazone | Category | Recorded status of rosiglitazone medication | No, Steady, Up or Down |
| acarbose | Category | Recorded status of acarbose medication | No, Steady, Up or Down |
| miglitol | Category | Recorded status of miglitol medication | No, Steady, Up or Down |
| troglitazone | Category | Recorded status of troglitazone medication | No, Steady, Up or Down |
| tolazamide | Category | Recorded status of tolazamide medication | No, Steady, Up or Down |
| examide | Category | Recorded status of examide medication | No, Steady, Up or Down |
| citoglipton | Category | Recorded status of citoglipton medication | No, Steady, Up or Down |
| insulin | Category | Recorded status of insulin medication | No, Steady, Up or Down |
| glyburide_metformin | Category | Recorded status of combined glyburide and metformin medication | No, Steady, Up or Down |
| glipizide_metformin | Category | Recorded status of combined glipizide and metformin medication | No, Steady, Up or Down |
| glimepiride_pioglitazone | Category | Recorded status of combined glimepiride and pioglitazone medication | No, Steady, Up or Down |
| metformin_rosiglitazone | Category | Recorded status of combined metformin and rosiglitazone medication | No, Steady, Up or Down |
| metformin_pioglitazone | Category | Recorded status of combined metformin and pioglitazone medication | No, Steady, Up or Down |
| change | Category | Indicates whether diabetes medication was changed during the encounter | Yes or No |
| diabetesmed | Category | Indicates whether any diabetes medication was prescribed | Yes or No |
| readmitted | Category | Indicates the patient's readmission status | NO, >30 or <30 |

## Missing Value Analysis

| Column | Missing Percentage | Observation |
| --- | ---: | --- |
| weight | 96.9% | Almost all the weight values are missing.|
| payer\_code | 39.6% |Considerable portion of payer information is unavailable|
| medical\_specialty | 49.1% |Half of the records do not specify medical specialty |

# Hospital Readmission Analysis – Analytical Questions

1. Is every encounter a unique hospital visit?
2. How many encounters result in readmission within 30 days?
3. Does the length of hospital stay relate to readmission?
4. Which age group has the highest number of hospital encounters?
5. Does readmission vary by gender?
6. Are patients with more previous inpatient visits more likely to be readmitted?
7. Does a change in diabetes medication relate to readmission?
8. Which primary diagnoses are most common among hospital encounters?
9. Does the number of procedures vary by readmission status?
10. Is readmission associated with glucose or HbA1c test results?

## Important Data Observations

- Each row represents a hospital encounter, not necessarily a unique patient.
- A patient may have multiple encounters.
- The `readmitted` column contains NO, \>30 and \<30.
- The `?` symbol represents missing information in the original dataset.
- The three admission-related ID columns require lookup tables for interpretation.
- Weight has substantial missing information and requires further assessment.
- No duplicate encounter IDs were found in the dataset.
- Multiple encounters can belong to the same patient.
- 16,773 patients had more than one hospital encounter.
- Multiple encounters belonging to the same patient are not duplicate records.
- 54,745 patients had only one hospital encounter.
- 16,773 patients had multiple hospital encounters.
- Some patients had a considerably higher number of encounters, with the maximum being 40.


### Age Group Analysis

- The 70–80 age group recorded the highest number of encounters (26,068 or 25.62%).
- The 0–10 age group recorded the lowest number of encounters (161 or 0.16%).
- Hospital encounters in this dataset are concentrated among older age groups.

### Gender and 30-Day Readmission Analysis

- Female encounters had an 11.25% readmission rate within 30 days.
- Male encounters had an 11.06% readmission rate within 30 days.
- The difference between the two groups was 0.19 percentage points.
- Both groups showed very similar 30-day readmission percentages.

### Previous Inpatient Visits and Readmission

- Encounters involving patients with no previous inpatient visits had an 8.44% 30-day readmission rate.
- The readmission percentage generally increased with the number of previous inpatient visits.
- Patients with 5 previous inpatient visits had a 31.40% readmission rate.
- Patients with 8 previous inpatient visits had a 44.37% readmission rate.
- This suggests an association between previous inpatient utilization and 30-day readmission.

### Medication Changes and 30-Day Readmission

- Encounters with diabetes medication changes had an 11.82% 30-day readmission rate.
- Encounters without medication changes had a 10.59% rate.
- The difference was 1.23 percentage points.
- Medication changes were associated with a slightly higher readmission percentage in this dataset.

### Most Common Primary Diagnoses

- Diagnosis code 428 was the most frequently recorded primary diagnosis, appearing in 6,862 encounters.
- Diagnosis code 414 ranked second, with 6,581 encounters.
- The top 10 diagnosis codes represent frequently recorded primary diagnoses in the dataset.
- Diagnosis codes follow the ICD-9-CM classification system.

### Number of Procedures and 30-Day Readmission

- Encounters involving one procedure had the highest 30-day readmission rate (12.21%).
- Encounters involving five procedures had the lowest rate (9.42%).
- Readmission percentages fluctuated across procedure counts.
- No consistent increasing or decreasing relationship was observed.

### Glucose Results and 30-Day Readmission

- Encounters with glucose results above 300 had the highest 30-day readmission rate (14.32%).
- Encounters with glucose results above 200 had a 12.46% readmission rate.
- Encounters with normal glucose results had an 11.36% readmission rate.
- The None category represents encounters without a recorded glucose result in this field.
- Higher glucose result categories showed higher readmission percentages in this analysis.

### HbA1c Results and 30-Day Readmission

- Encounters without a recorded HbA1c result had the highest 30-day readmission rate (11.42%).
- Encounters with HbA1c results above 7 had a 10.05% readmission rate.
- Encounters with HbA1c results above 8 had a 9.87% readmission rate.
- Encounters with normal HbA1c results had the lowest rate (9.66%).
- No consistent increase in readmission percentage was observed across the recorded HbA1c categories.

## Data Source

UCI Machine Learning Repository – Diabetes 130-US Hospitals for Years 1999–2008.

https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008