# SMOKING-AND-HEALTH-DASHBOARD

**Student:** SOMIKA KUMARI  |  **Tool used:** Microsoft Power BI

## 1. Project overview
This dashboard was build to monitor patient-level smoking habits, clinical health indicators, and organ-wise conditions. It enables stakeholders to track core patient KPIs, compare health risks across blood pressure and age segments, and filter insights by gender, region, and smoking status for exploratory, data-driven decision-making.

## 2. Dataset
- **Size:** 10,000 rows and 15 columns 
- **Date range:** January 1, 2021 to September 30, 2026 (`Diagnosis_Date`)
- **Brief requirements covered:**
  - **Objective 1:** Track overall patient health using 4 core KPIs (Total Patients, Total Current Smokers, Patients with Recorded Organ Category, and Patients with Recorded Health Condition).
  - **Objective 2:** Create DAX calculated columns for `Age Group` and `BP Risk Category`.
  - **Objective 3:** Analyse average cigarettes per day by smoking status, organ-wise health condition distribution, smoking status distribution, and average cholesterol across BP risk categories.
  - **Objective 4:** Analyse current smokers across age groups and the distribution of recorded health conditions across smoking groups.

## 3. Data preparation
- **Checks done:** Verified all 15 columns in Power BI—confirmed 0 missing values, 0 duplicate rows, and accurate data types (`Whole Number` / `Decimal Number` for clinical metrics and `Date` for `Diagnosis_Date`).
- **Fields I created (DAX Calculated Columns):**
  - `Age Group`: Categorised patients (aged 18–85) into `18-29`, `30-44`, `45-59`, and `60+` using `SWITCH(TRUE(), ...)`.
  - `BP Risk Category`: Classified patients using `Systolic_BP_mmHg` and `Diastolic_BP_mmHg` into `High` (Systolic ≥ 130 or Diastolic ≥ 80), `Elevated` (Systolic 120–129 and Diastolic < 80), and `Lower Range`.
- **How I treated unrecorded categories:** Records labelled `"No Recorded Organ Condition"` in `Diagnosed_Organ` and `"No Diagnosed Condition"` in `Health_Condition` were kept in the dataset to preserve the 10,000-patient baseline, but explicitly excluded inside the respective KPI measures so only active/recorded cases are counted.

## 4. KPI definitions
- **Total Patients** = `COUNTROWS('Smoking_Health_Analysis')` *(Result: 10,000)*
- **Total Current Smokers** = `CALCULATE(COUNTROWS('Smoking_Health_Analysis'), 'Smoking_Health_Analysis'[Smoking_Status] = "Current Smoker")` *(Result: 3,015)*
- **Patients with Organ Category** = `CALCULATE(COUNTROWS('Smoking_Health_Analysis'), 'Smoking_Health_Analysis'[Diagnosed_Organ] <> "No Recorded Organ Condition")` *(Result: 7,227)*
- **Patients with Health Condition** = `CALCULATE(COUNTROWS('Smoking_Health_Analysis'), 'Smoking_Health_Analysis'[Health_Condition] <> "No Diagnosed Condition")` *(Result: 5,772)*

## 5. Dashboard preview
<img width="1323" height="731" alt="Screenshot 2026-11-30 133610" src="https://github.com/user-attachments/assets/a6be01c9-76f3-4633-a2ec-b9af0148c38a" />


## 6. Key findings
1. **Heavy smoking concentration in older adults:** Current smokers make up **30.15%** (3,015) of the patient base and consume an average of **17.11 cigarettes per day**. The **60+ age group** accounts for the largest share of current smokers at **37.28%** (1,124 patients), followed by 45–59 at **23.71%** (715 patients).
2. **Lungs and Heart dominate recorded conditions:** Out of 5,772 patients with a diagnosed health condition, **Lungs** account for the highest share at **33.89%** (1,956 patients), followed by **Heart** at **21.10%** (1,218 patients)—meaning respiratory and cardiovascular issues together represent over half of all diagnosed cases.
3. **High BP affects the majority, while cholesterol stays uniform:** **60.49%** of all patients (6,049) fall into the **High BP Risk Category**. However, average total cholesterol remains nearly flat across all three BP tiers (**197.81 mg/dL** for High, **195.73 mg/dL** for Elevated, and **195.35 mg/dL** for Lower Range), indicating that elevated blood pressure in this cohort is not solely driven by cholesterol spikes.
4. **High baseline morbidity across all smoking statuses:** Recorded health condition prevalence is high across all three groups—**58.41%** among Never Smoked (2,490 of 4,263), **57.45%** among Current Smokers (1,732 of 3,015), and **56.94%** among Former Smokers (1,550 of 2,722)—showing that non-smoking factors also contribute significantly to the overall patient caseload.

## 7. Recommendations
1. **Prioritise cessation programmes for patients aged 45+:** Because **60.99%** of all current smokers are aged 45 or older (with 60+ alone representing 37.28%) and average 17.11 cigarettes/day, healthcare teams should target smoking cessation counselling and lung screening specifically at older adult cohorts where cumulative risk is highest.
2. **Allocate specialist capacity toward pulmonary and cardiac care:** With Lungs (33.89%) and Heart (21.10%) driving the bulk of diagnosed conditions, management should prioritise resource planning, diagnostic screening, and preventive outreach for respiratory and cardiovascular departments.
3. **Screen blood pressure independently of cholesterol levels:** Since 60.49% of patients have High BP even when average cholesterol hovers near ~195–198 mg/dL across all BP groups, routine hypertension screening should be enforced for all patients regardless of whether their lipid profile appears borderline or normal.

## 8. How to use the dashboard
Use the three dropdown slicers in the top-right header to dynamically filter all KPI cards and charts:
- **Gender:** Filter metrics across `Female`, `Male`, and `Other`.
- **Smoking_Status:** Isolate `Current Smoker`, `Former Smoker`, or `Never Smoked` cohorts.
- **Region:** Compare patient health trends across `North`, `South`, `East`, `West`, and `Central`.

Clicking any bar, column, or donut slice also cross-filters the remaining visuals on the page.

## 9. Limitations
- **Exploratory only:** This dashboard is designed strictly for educational and exploratory analysis; it does not establish medical diagnoses or prove causation between smoking and specific health conditions.
- **Unrecorded clinical details:** 2,773 patients have `"No Recorded Organ Condition"` and 4,228 have `"No Diagnosed Condition"`, which may reflect undiagnosed cases rather than confirmed absence of disease.
- **No longitudinal tracking:** Each row represents a single snapshot per `Patient_ID`, so the dashboard cannot track how an individual patient's BP, cholesterol, or health condition progresses over time.
