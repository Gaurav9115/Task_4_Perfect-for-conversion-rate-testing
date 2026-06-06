# Task_4_Perfect-for-conversion-rate-testing
# A/B Testing Analysis on E-commerce Website

## Project Overview

This project performs statistical A/B Testing on an e-commerce landing page dataset to determine whether a new landing page improves conversion rates compared to the old landing page.

The analysis includes hypothesis testing, statistical validation, confidence interval visualization, randomization checks, and business recommendations.

---

# Dataset Information

Dataset Columns:

```python
['user_id', 'timestamp', 'group', 'landing_page', 'converted']
```

## Column Description

| Column       | Description                      |
| ------------ | -------------------------------- |
| user_id      | Unique user identifier           |
| timestamp    | Time of user visit               |
| group        | Control or Treatment group       |
| landing_page | Old page or new page             |
| converted    | 1 = Converted, 0 = Not Converted |

---

# Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* SciPy
* Statsmodels
* Jupyter Notebook

---

# Statistical Techniques Applied

## 1. Two-Proportion Z-Test

Used to compare conversion rates between:

* Control Group
* Treatment Group

### Hypotheses

### Null Hypothesis (H0)

New landing page conversion rate ≤ Old landing page conversion rate

### Alternative Hypothesis (H1)

New landing page conversion rate > Old landing page conversion rate

---

## 2. Chi-Square Test

Used to check whether conversion depends on group assignment.

---

## 3. Confidence Interval Analysis

95% confidence intervals were calculated and visualized to compare conversion performance.

---

## 4. Randomization Check

Validated equal distribution of users between control and treatment groups.

---

## 5. Sample Size Calculation

Performed power analysis to estimate the required sample size per group.

---

# Project Workflow

1. Import Libraries
2. Load Dataset
3. Data Cleaning
4. Remove Duplicate Users
5. Randomization Validation
6. Conversion Rate Analysis
7. Two-Proportion Z-Test
8. Chi-Square Test
9. Confidence Interval Visualization
10. Business Insights & Recommendations

---

# Key Findings

* The new landing page did not significantly improve conversions.
* Conversion improvement observed: -0.15%
* Statistical testing showed insufficient evidence to reject the null hypothesis.
* Recommendation: Continue testing before deployment.

---

# Business Recommendation

* Do not fully deploy the new landing page yet.
* Continue experimentation and optimization.
* Collect more user data for stronger statistical confidence.

---

# Visualization Included

* Group Distribution Bar Chart
* Confidence Interval Plot

---

# Sample Output

```python
Z-Score : -1.31
P-Value : 0.905

Conversion Improvement:
-0.15%

Recommendation:
Continue testing.
```

---

# Project Structure

```text
AB_Testing_Project/
│
├── ab_test_data.csv
├── AB_Testing.ipynb
├── README.md
└── images/
```

---

# How to Run the Project

## Install Required Libraries

```bash
pip install pandas numpy matplotlib scipy statsmodels
```

## Run Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
AB_Testing.ipynb
```

---

# Learning Outcomes

This project demonstrates:

* A/B Testing
* Hypothesis Testing
* Statistical Analysis
* Data Visualization
* Experimental Design
* Business Decision Making
