Healthcare Analysis Dashboard (Power BI)

An interactive 2-page Power BI dashboard that analyzes 55.5K patient records to track admissions, revenue, and patient demographics, with slicers for doctor, hospital, insurance provider, and date range.

Project Overview

Hospitals need a quick way to see how many patients they admit, who those patients are, and where revenue comes from. This project turns a raw healthcare dataset into a clean, filterable dashboard that answers those questions.

Dashboard pages

Overview – patient volume and demographics (blood type, medical condition, medication, insurance provider, gender, age group, admission type, test results) and the admission trend by year.
Financial Analysis – billing by insurance provider, billing by hospital, top 5 doctors by revenue, and revenue by year.
KPIs
KPI	Value
Number of Admissions	40.235K
Total Revenue	1.42bn
Total No. of Hospitals	39.876K
Total No. of Doctors	40.341K
Patient Records	55.5K
Key Insights
Revenue is spread evenly across insurers. Cigna is highest at 287M and Aetna lowest at 279M, a gap of only about 3%.
Yearly revenue is steady. It rose from 190M in 2019 to 287M in 2020, then stayed at about 280M a year through 2023. 2024 shows 98M and 3.9K admissions, which looks like an incomplete year.
Top performers. Michael Smith is the highest-revenue doctor (0.78M from 27 patients) and Johnson PLC is the highest-revenue hospital (1.08M).
Patient mix is very balanced. Gender is split almost 50/50, each of the 6 medical conditions covers about 9.2K–9.3K patients, and admission types and test results are each about one-third of records.
Age groups. Middle Age is the largest group (37.16%), followed by Young (31.96%), Old (29.28%), and Teen (1.6%).
Data Preparation
Cleaned the patient Name column in Power Query (underscores to spaces, trimmed, proper case):
m
let
    cleanName = Text.Trim(Text.Replace([Name], "_", " ")),
    properName = Text.Proper(cleanName)
in
    properName
Created an Age Bucket calculated column in DAX to group patients by age:
dax
Age Bucket =
SWITCH(
    TRUE(),
    healthcare_dataset[Age] <= 18, "Teen",
    healthcare_dataset[Age] <= 40, "Young",
    healthcare_dataset[Age] <= 65, "Middle Age",
    "Old"
)
Tools Used
Power BI Desktop (Power Query, DAX, interactive visuals, slicers, page navigation)
Repository Contents
File	Description
Healthcare_Analysis.pbix	Power BI dashboard file
Healthcare_Analysis.pdf	PDF export of both dashboard pages
images/	Dashboard screenshots
Dashboard Preview

Overview Financial Analysis

How to Use
Download Healthcare_Analysis.pbix.
Open it in Power BI Desktop.
Use the slicers (Doctor, Hospital, Insurance Provider, Date of Admission) and the page buttons to explore the data.
Author

Soham Rajapurkar LinkedIn | GitHub
