# Marketing A/B Testing – Data Analytics Project

## Project Overview

This project analyzes the performance of two marketing experiment groups — **Ad** and **PSA** — to evaluate whether displaying advertisements leads to a higher conversion rate.

The project uses Python, MySQL and Power BI to clean data, perform exploratory analysis, conduct statistical hypothesis testing, and build an interactive dashboard.

## Business Objective

- Compare conversion rates between the Ad and PSA groups.
- Analyze the relationship between advertising frequency and conversions.
- Identify patterns in user exposure by day and hour.
- Determine whether the difference in conversion rates is statistically significant.
- Present actionable findings through an interactive Power BI dashboard.

## Tools & Technologies

- **Python:** Data cleaning, exploratory data analysis and statistical testing.
- **Pandas & NumPy:** Data manipulation and analysis.
- **MySQL:** Data storage, SQL queries and analysis.
- **Power BI:** Interactive dashboards and DAX measures.
- **Jupyter Notebook / Google Colab:** Python analysis environment.

## Dataset

**Source:** [Marketing A/B Testing Dataset – Kaggle](https://www.kaggle.com/datasets/faviovaz/marketing-ab-testing)

The dataset contains approximately 588,101 user records.

Key columns:
- `user_id` – Unique user identifier
- `test_group` – Ad or PSA experiment group
- `converted` – Whether the user converted (0 or 1)
- `total_ads` – Total advertisements seen by the user
- `most_ads_day` – Day on which the user saw the most advertisements
- `most_ads_hour` – Hour during which the user saw the most advertisements

## Project Workflow

### 1. Data Cleaning – Python
- Loaded and inspected the original dataset.
- Removed the unnecessary index column.
- Checked for missing values and duplicate records.
- Converted the conversion field into numeric format (0 and 1).
- Prepared cleaned datasets for analysis and MySQL import.

### 2. Data Storage – MySQL
- Created the `ab_testing_project` database.
- Created staging and cleaned tables.
- Imported the cleaned dataset.
- Performed SQL-based exploratory data analysis.
- Analyzed user distribution, conversions and advertising frequency.

### 3. Statistical Analysis – Python
Performed a two-proportion Z-test to compare conversion rates between the Ad and PSA groups.

**Hypothesis:**
- H0: The conversion rates of the Ad and PSA groups are equal.
- H1: The conversion rates of the Ad and PSA groups are different.

**Significance level:** 0.05

**Statistical Results:**

| Metric | Result |
|---|---:|
| Z-Statistic | 7.3701 |
| P-Value | 1.7053 × 10⁻¹³ |
| Absolute Conversion Lift | 0.7692 percentage points |
| 95% CI Lower Bound | 0.5873 percentage points |
| 95% CI Upper Bound | 0.9360 percentage points |

**Conclusion:** The p-value is below 0.05, and the confidence interval for the conversion lift is entirely above zero. Therefore, the null hypothesis is rejected. The Ad group's conversion rate is statistically significantly higher than the PSA group's conversion rate.

### 4. Power BI Dashboard

Created a three-page interactive dashboard.

**Page 1 – Experiment Overview**
- Total Users
- Total Conversions
- Overall Conversion Rate
- Conversion Rate by Experiment Group
- User Distribution by Group
- Conversion Trends by Day and Hour

**Page 2 – Advertising Performance**
- Total Ad Impressions
- Average Ads Seen
- Highest Ad Frequency
- Conversion Rate by Ad Frequency
- User Distribution by Ad Frequency
- Conversion Comparison by Group and Frequency

**Page 3 – Statistical Results**
- Conversion Rate Comparison
- 95% Confidence Interval for Conversion Lift
- Sample Size Distribution
- Conversion Outcomes by Experiment Group
- Statistical Test Decision

## Key Findings

1. The Ad group achieved a higher conversion rate than the PSA group.
2. The observed absolute conversion lift was approximately 0.77 percentage points.
3. The statistical test indicates a significant difference in conversion rates.
4. The 95% confidence interval ranges from approximately 0.59 to 0.94 percentage points.
5. The experiment groups have an imbalanced sample distribution, which should be considered when interpreting the results.

## Limitations

- The dataset does not contain revenue, advertising spend or profit information, so ROI cannot be evaluated.
- The experiment groups have unequal sample sizes.
- Advertising frequency patterns show associations and should not automatically be interpreted as causal effects.

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Python Data Analysis
- SQL Querying
- MySQL Database Management
- Statistical Hypothesis Testing
- A/B Testing
- Power BI Dashboard Development
- DAX Measures and Data Visualization
- Business Insight Generation

## Project Outcome

This project demonstrates an end-to-end data analytics workflow, from raw dataset preparation and SQL analysis to statistical testing and interactive business intelligence reporting.
