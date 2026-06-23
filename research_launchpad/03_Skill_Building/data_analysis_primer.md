# Data Analysis Primer

## Overview

The Data Analysis Primer introduces undergraduate researchers to the fundamentals of working with data — from understanding data types to choosing and running basic analyses. It is tool-agnostic but offers practical walkthroughs in Excel, Python, and R.

---

## Learning Objectives

- Understand the difference between data types (categorical, numerical, ordinal)
- Choose the right analysis technique for the right type of data
- Perform and interpret descriptive statistics
- Understand what statistical significance means and doesn't mean
- Get started with at least one analysis tool

---

## Module Sections

### 1. Types of Data

| Type | Description | Examples |
|---|---|---|
| **Nominal / Categorical** | Labels with no order | Gender, species, country |
| **Ordinal** | Labels with meaningful order | Likert scale (1–5), rankings |
| **Interval** | Numeric, no true zero | Temperature in °C, year |
| **Ratio** | Numeric with true zero | Height, reaction time, income |

---

### 2. Descriptive Statistics
- Measures of central tendency: mean, median, mode
- Measures of spread: range, standard deviation, variance, IQR
- Visualizing distributions: histograms, box plots, bar charts

---

### 3. Introduction to Inferential Statistics
- What a hypothesis test is (null hypothesis vs. alternative)
- p-values: what they mean, and the common misinterpretations
- Confidence intervals
- Overview of common tests:

| Test | Use Case |
|---|---|
| t-test | Compare means of two groups |
| ANOVA | Compare means of 3+ groups |
| Chi-square | Compare categorical distributions |
| Pearson correlation | Relationship between two numeric variables |
| Linear regression | Predict a numeric outcome from predictors |

---

### 4. Tool Walkthroughs

#### Excel
- Pivot tables for summarizing data
- AVERAGE, STDEV, COUNTIF formulas
- Creating a chart from a table

#### Python (pandas + matplotlib)
- Loading a CSV: `pd.read_csv()`
- Basic summary: `df.describe()`
- Simple plot: `df['column'].hist()`

#### R (base + ggplot2)
- Loading data: `read.csv()`
- Summary stats: `summary()`
- Plot: `ggplot(df, aes(x=var)) + geom_histogram()`

---

### 5. Data Ethics and Integrity
- Never manipulate data to fit a hypothesis
- Understand the difference between correlation and causation
- Document every transformation applied to raw data

---

## Estimated Time
~ 60–90 minutes

---

## Related Documents
- [[research_methods_101]]
- [[reading_papers_guide]]
- [[poster_presentation]]
