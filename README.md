# Data Professional Survey Analysis

An interactive Power BI dashboard analyzing career and demographic data from over 600 data professionals. 

This project takes raw, unstructured survey data from a CSV file and processes it through Power Query for data cleansing and transformation, culminating in a dynamic visualization dashboard that highlights global salary disparities, popular technologies, and work-life balance satisfaction.

![Power BI Dashboard](dashboard_powerBI.png)

## Data Cleaning and Transformation (Power Query)
The raw survey data required significant standardization before visualization. All data transformations were handled utilizing Power Query:
* **Categorical Standardization:** Standardized inconsistent, free-text fields (e.g., job titles and favorite programming languages) by splitting columns using custom delimiters like parentheses and colons to group similar roles and technologies.
* **Numeric Conversion for Salary Data:** The raw salary data was collected as text-based ranges (e.g., "106k-125k"). Stripped text characters like "k", "-", and "+" using the Replace Values function, and authored custom column logic to calculate the numeric average of the salary ranges to enable quantitative salary analysis.
* **Data Structuring:** Removed irrelevant columns and filtered out empty records to optimize performance and reduce clutter in the final data model.

## Data Visualization (Power BI)
The dashboard was designed to provide high-level insights at a glance, utilizing standard visual types:
* **Cards:** Used for high-level metrics, displaying the total count of survey takers and the average age.
* **Stacked Bar & Column Charts:** Built to visualize the average salary broken down by specific job titles, as well as the count of voters for their favorite programming languages.
* **Tree Map:** Implemented an interactive country map to allow users to filter the entire dashboard by the respondent's location.
* **Gauge Charts:** Configured with minimum and maximum values (0 to 10) to visualize the average respondent's happiness with their work-life balance and salary.
* **Donut Chart:** Displayed the perceived difficulty of breaking into the data industry, segmented by percentages.

## Files in this Repository
* `Survey Data.xlsx`: The raw survey data file.
* `Data Professional Survey Breakdown.pbix`: The completed Power BI project file containing the data model, applied Power Query steps, and final dashboard.
* `dashboard_powerBI.png`: A static snapshot of the completed interactive dashboard.