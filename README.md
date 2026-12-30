# Hospital_Readmission_Risk_Analysis
Hospital Readmission Risk Analysis (SQL)

Summary
Analyzed 10 years of diabetes patient data from 130 U.S. hospitals to identify who is most at risk of returning within 30 days, so care teams can target follow-up.

Key Findings
- Circulatory and diabetes diagnoses had the highest readmission rates, both above average.
- More inpatient visits in the past year meant a much higher readmission risk.
- Readmission rates differed noticeably by where patients went after discharge.

Recommendations
- Prioritize follow-up for patients with prior inpatient visits.
- Add care coordination for circulatory and diabetes patients.
- Review discharge processes for destinations with high readmission rates.

Approach
- Cleaned about 100,000 hospital visits: handled missing values, kept one visit per patient, and removed patients who died or went to hospice.
- Compared readmission rates by age, admission type and diagnosis.
- Grouped patients by risk using medication use, number of diagnoses and prior visits.

Tools and Skills
MySQL Workbench, CTEs, window functions (RANK, NTILE), CASE statements, correlated subqueries, joins

Data Source
Diabetes 130-US Hospitals, 1999-2008, UCI Machine Learning Repository (CC BY 4.0)
