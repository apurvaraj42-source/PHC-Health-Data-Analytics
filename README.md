# PHC-Health-Data-Analytics# AI-Assisted Health Data Analytics Dashboard for Primary Health Centres

## Project Overview
This project demonstrates how data analytics and Artificial Intelligence (AI) can help organise and understand healthcare-related information at Primary Health Centres (PHCs).

The project uses a synthetic dataset and Microsoft Excel and Power BI to analyse patient visits, service utilisation, monthly trends and referral patterns.

## Objectives
- Organise and clean healthcare visit data.
- Analyse monthly patient visit trends.
- Examine service-wise and area-wise distribution.
- Monitor referral and follow-up records.
- Develop an interactive Power BI dashboard.
- Explore the use of AI for explaining data findings.

## Tools and Technologies
- Microsoft Excel – Data cleaning and analysis.
- Microsoft Power BI – Dashboard development.
- DAX – KPI calculations.
- Artificial Intelligence – Plain-language summaries and interpretation.

## Dataset Information
The initial dataset contains 1,200 fictional healthcare visit records covering January to June 2026.

After data cleaning, 1,190 records remained.

The dataset includes Visit ID, Visit Date, Age Group, Gender, Area, Service Category, Medicines Dispensed, Cost and Status.

**Note:** All data used in this project is synthetic. No real patient records or personal medical information have been used.

## Data Cleaning
The following steps were performed:
1. Removed 10 duplicate records.
2. Standardised inconsistent category names.
3. Labelled missing categorical values as Unknown.
4. Filled seven missing cost values using the median.
5. Created additional fields for monthly and referral analysis.

## Key Findings
- Total visits: 1,190
- Treated visits: 904
- Follow-up due: 192
- Referred visits: 88
- Referral percentage: 7.4%
- Average daily visits: 6.57

General OPD recorded the highest number of visits, with 463 records.

January recorded the highest monthly visit count, with 217 records.

These are findings from the synthetic dataset only.

## Power BI Dashboard
The dashboard contains five KPI cards:
- Total Visits
- Total Referred
- Referred Visit Percentage
- Total Follow-up Due
- Average Daily Visits

It also includes monthly trends, service-wise distribution, area-wise distribution and patient status visualisations.

Interactive filters are available for Month, Area, Gender and Service Category.

## Role of Artificial Intelligence
AI is used as an assistance tool to summarise numerical findings and explain trends in simple language.

AI-generated observations must be checked against the dataset. AI is
