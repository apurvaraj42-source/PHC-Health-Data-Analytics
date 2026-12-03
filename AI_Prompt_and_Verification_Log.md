# AI Prompt and Verification Log

## Project Title
AI-Assisted Health Data Analytics Dashboard for Primary Health Centres

## 1. Purpose
This document records the AI prompts used or proposed for analysing and explaining the synthetic PHC dataset.

The purpose is to demonstrate how AI can help convert numerical findings into simple explanations while maintaining accuracy through human verification.

## 2. Use of AI
AI assistance is intended for:
- Summarising dataset findings.
- Explaining monthly visit patterns.
- Describing service-wise distribution.
- Preparing plain-language observations.
- Supporting project documentation.

AI is not used for medical diagnosis or treatment recommendations.

## 3. Prompts and Verification

### Prompt 1: Overall Dataset Summary
**Prompt:**

"Summarise the total number of visits, treated cases, follow-up due records and referred visits using only the provided dataset."

**Verification:**
The results were compared with the cleaned dataset.

- Total visits: 1,190
- Treated visits: 904
- Follow-up due: 192
- Referred visits: 88

### Prompt 2: Monthly Visit Trends
**Prompt:**

"Identify the month with the highest and lowest number of recorded visits. Do not assume reasons for the changes."

**Verification:**
The monthly summary was checked.

- Highest: January – 217 visits.
- Lowest: February – 166 visits.

### Prompt 3: Service Utilisation
**Prompt:**

"Identify the most frequently recorded service category and summarise the service-wise distribution."

**Verification:**
The service summary was checked.

- General OPD: 463
- Fever / Infection: 199
- Maternal and Child Health: 193
- Immunisation: 181
- Chronic Disease: 154

### Prompt 4: Referral Analysis
**Prompt:**

"Calculate the percentage of referred visits using the total number of records and the number marked as Referred."

**Verification:**

88 / 1,190 × 100 = approximately 7.4%.

The calculation matches the dataset.

## 4. Verification Principles
1. Numerical values must match the cleaned dataset.
2. Percentages must be independently checked.
3. AI must not invent missing information.
4. Possible explanations must not be presented as established facts.
5. No medical diagnosis or treatment recommendation should be generated.
6. Synthetic data must not be described as real patient data.

## 5. Limitations
AI-generated content may contain incorrect calculations or assumptions. Human verification is necessary before including AI-generated statements in the final report.

Only prompts actually run and outputs actually checked should be marked as completed.

## 6. Conclusion
AI can assist in simplifying data analysis and communicating findings. However, its output must always be checked against the original dataset.

This project uses AI as a supporting tool rather than an independent decision-maker.
