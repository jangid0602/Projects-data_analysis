
# Project Title

A brief description of what this project does and who it's for

# Loan Default & Risk Analytics Dashboard

A multi-page Power BI analytics report backed by **Microsoft SQL Server** that helps lending teams and risk stakeholders evaluate loan portfolio volume, borrower demographics and credit profiles, employment-wise and year-over-year default patterns, and year-to-date loan trends.

---

## Problem Statement

Financial institutions and lending teams need visibility into how borrower profiles, credit standing, employment status, and loan purposes relate to loan volume and default risk. By consolidating loan records from **Microsoft SQL Server** into an interactive **Power BI** report across three focused pages, stakeholders can:

- Track total loan volume across loan purposes, education levels, age groups, and credit score segments.
- Monitor **Default Rate** across **Employment Types** and across **Years (2013–2018)** to spot higher-risk segments and periods.
- Evaluate **Year-over-Year (YoY)** changes in loan amount and default loans alongside **Year-to-Date (YTD)** loan accumulation across credit score bins and marital status.

---

## Dataset Overview

The dataset contains loan application, borrower demographic, financial, and repayment records (`LoanID`, `Age`, `Income`, `LoanAmount`, `CreditScore`, `MonthsEmployed`, `NumCreditLines`, `InterestRate`, `LoanTerm`, `DTIRatio`, `Education`, `EmploymentType`, `MaritalStatus`, `HasMortgage`, `HasDependents`, `LoanPurpose`, `HasCoSigner`, `Default`, and `Loan Date (DD/MM/YYYY)`).

---

## Steps Followed

- **Step 1 — Load Dataset into Microsoft SQL Server:** Imported the loan dataset into **Microsoft SQL Server**, structuring tables and verifying column data types (`INT`, `DECIMAL`/`FLOAT`, `VARCHAR`, `DATE`) before connecting to Power BI.
- **Step 2 — Connect Microsoft SQL Server to Power BI Desktop:** Connected Power BI Desktop to the SQL Server database/table and imported the data model for reporting.
- **Step 3 — Inspect Data Quality & Columns in Power Query:** Opened Power Query Editor and reviewed columns, data types, and missing/null or formatting inconsistencies across fields such as `Loan Date (DD/MM/YYYY)`, `CreditScore`, `EmploymentType`, `MaritalStatus`, `Education`, and `Default`.
- **Step 4 — Organize Measures in Dedicated Measure Tables:** Created organized measure tables (`Measures Table 1`, `Measures Table 2`, `Measure Table 3`) to keep calculated DAX metrics separate from raw data columns.
- **Step 5 — Build Calculated Columns & Bins:** Created age group groupings (`Adults`, `Middle Age Adults`, `Senior Citizens`, `Teen`), credit score categories/bins (`Low`, `Very Low`, `Medium`, `High`), and year fields for trend analysis.
- **Step 6 — Develop Core DAX Measures (Default Rate, YoY, and YTD):** Built DAX measures for **Default Rate**, **YoY Loan Amount Change**, **YoY Default Loan Change**, and **YTD Loan Amount**, using `CALCULATE`, `DIVIDE`, `ALLEXCEPT`, `DATESYTD` / `TOTALYTD`, and variables (`VAR`) carefully according to filter context behavior.
- **Step 7 — Design Page 1 (`Loan_default oveview`):** Built visuals for **Loan Amount by Purpose**, **Average Income by Employement Type**, **Default Rate by Employment Type**, **Average Loan Amount by Age Groups**, and **Default Rate by Year (2013–2018)**.
- **Step 8 — Design Page 2 (`Applicant Demographics & Financial Profile`):** Built visuals for **Median Loan Amount by Credit Score Category**, **Average Loan Amount by Age Group and Marital Status**, **Total Loan(Adults) by Credit Score Bins**, **Loan for Middle Age Adults by Has Mortgage/Dependence**, and **No of Loans by Education Type**.
- **Step 9 — Design Page 3 (`Financial Risk Matrics`):** Built visuals for **YOY Loan amount change by Year**, **YOY default loan change by Year**, and **YTD Loan amount by Credit Score Bins and Marital Status**.
- **Step 10 — Format & Publish Report:** Applied consistent titles, headers, borders, and data labels across report pages, and published/saved the report in Power BI.

---


---

## Key Insights from the Report

### [1] Loan Amount & Default Rate Overview (`Loan_default oveview`)
- **Loan Amount by Purpose:** **Home** leads at **6,545M**, followed closely by **Business** (**6,522M**), **Education** (**6,511M**), **Auto** (**6,501M**), and **Other** (**6,498M**).
- **Average Income by Employment Type:** **Full-time** borrowers have the highest average income (**82,890**), ahead of **Self-employed** (**82,447**), **Part-time** (**82,389**), and **Unemployed** (**82,272**).
- **Default Rate by Employment Type:** Default rate is highest for **Unemployed** (**3.39**), followed by **Part-time** (**3.01**), **Self-employed** (**2.86**), and lowest for **Full-time** (**2.36**).
- **Average Loan Amount by Age Groups:** **Adults** have the highest average loan amount (**127,901**), followed by **Middle Age Adults** (**127,459**), **Senior Citizens** (**127,355**), and **Teen** (**126,674**).
- **Default Rate by Year (2013–2018):** Peaks in **2016** (**11.748**) and **2015** (**11.702**), with **2013** at **11.623**, **2018** at **11.595**, **2017** at **11.504**, and **2014** at **11.502**.

### [2] Applicant Demographics & Financial Profile
- **Median Loan Amount by Credit Score Category:** Ranges from **128,397** (**Low**) and **127,764** (**Medium**) to **127,515** (**Very Low**) and **127,149** (**High**).
- **Total Loan (Adults) by Credit Score Bins:** Concentrated in **Medium** (**4.6bn**) and **High** (**4.5bn**), compared to **Very Low** (**2.3bn**) and **Low** (**1.1bn**).
- **Loan for Middle Age Adults by Has Mortgage/Dependence:** Shows balanced loan volumes around **3.12bn–3.14bn** across `True` and `False` categories.
- **No of Loans by Education Type:** Highest for **Bachelor's** (**64,366**), followed by **High School** (**63,903**), **Master's** (**63,541**), and **PhD** (**63,537**).

### [3] Financial Risk Metrics (YoY & YTD)
- **YOY Loan Amount Change by Year (2013–2018):** Shows sharp swings—including **+1.30071** in **2015** and **+1.72877** in **2018**, contrasted with dips in **2014** (**-1.53072**) and **2017** (**-1.08435**).
- **YOY Default Loan Change by Year (2013–2018):** Fluctuates across years, with notable positive spikes in **2015** (**2.7**) and **2018** (**1.9**) and drops in **2014** (**-2.6**) and **2017** (**-2.8**).
- **YTD Loan Amount by Credit Score Bins and Marital Status:** Tracks cumulative YTD loan amounts across **Medium**, **High**, **Very Low**, and **Low** credit score bins segmented by **Divorced**, **Married**, and **Single** borrowers.
