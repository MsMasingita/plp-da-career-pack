# Data Analytics Interview Preparation

## Part 1: Project Scoping & Data Collection

### 1. Project Understanding
**Question:** Can you briefly explain what your project is about and what you want to discover from the data?

**Answer:**
My project looks at adult obesity and physical inactivity across different states and territories in the United States between 2011 and 2016.

I wanted to understand how obesity changed over time, whether there was a relationship between obesity and physical inactivity, and whether obesity rates differed across household income groups.

I also wanted to identify the geographic areas with the highest obesity prevalence. The bigger goal was to use the findings to help a public health stakeholder understand where further investigation and preventive-health efforts might be needed.

---

### 2. Data Collection
**Question:** Where would you look for reliable data about obesity and physical inactivity in the United States?

**Answer:**
I would start with the Centers for Disease Control and Prevention, also known as the CDC, because it collects and publishes public health data in the United States.

For my project, I used data from the Behavioural Risk Factor Surveillance System, or BRFSS. I considered it suitable because it provides information on health-related behaviours and conditions, including adult obesity and physical inactivity.

I would also check where the data came from, the years covered, how the variables were measured and whether the dataset has documentation explaining its limitations.

---

## Part 2: Tools & Data Preparation

### 3. Excel
**Question:** If you receive a dataset containing obesity rates for different US states, how would you use Excel to explore it?

**Answer:**
I would first open the dataset in Excel and familiarise myself with its structure, so I understand what each column represents.

I would check whether there are missing values, duplicates or inconsistencies. Then I would use filters and sorting to look at particular states or years.

I could also use PivotTables to summarise obesity rates by state or year, calculate averages, and compare different areas. Finally, I would use charts, such as bar charts or line charts, to make the patterns easier to understand.

I think Excel is useful for an initial exploration because it allows you to organise, summarise and visualise data without necessarily writing code.

---

### 4. Data Cleaning
**Question:** What would you do if your dataset contained missing values or duplicate records?

**Answer:**
I would first investigate how many missing values and duplicate records there are and where they occur.

For missing values, I wouldn't immediately delete everything. I would try to understand why the values are missing and whether removing those records would affect the analysis. Depending on the situation, I could remove incomplete records, use an appropriate method to handle the missing values, or keep them if they are still useful for other parts of the analysis.

For duplicates, I would check whether they are genuine duplicate records or whether they only look similar but represent different observations. If they are confirmed duplicates, I would remove them.

In my project, I had to deal with missing values, metadata columns and inconsistent records before I could analyse the data properly.

---

### 5. SQL
**Question:** How would you retrieve all obesity records for a particular US state from a database?

**Answer:**
I would use a `SELECT` statement to retrieve the records and a `WHERE` clause to filter the data for the state I want.

For example, if I wanted to retrieve obesity records for Mississippi, I could write:

```sql
SELECT *
FROM survey_health_data
WHERE state = 'Mississippi'
AND question = 'Adult obesity';
```

I would use `SELECT` to specify the information I want, `FROM` to identify the table, and `WHERE` to apply the conditions. This would return the records that match both conditions.

---

### 6. Python
**Question:** Which Python libraries would you use for data analysis, and what would you use them for?

**Answer:**
I would mainly use Pandas, NumPy, Matplotlib and Seaborn.

Pandas is useful for working with datasets, cleaning data, filtering records and performing calculations.

NumPy supports numerical operations and calculations.

Matplotlib and Seaborn are useful for creating visualisations. Matplotlib gives me control over the charts, while Seaborn makes it easier to create statistical visualisations.

I would also use SciPy for statistical tests, such as the t-test I used in my project.

I chose Python because it allowed me to combine data preparation, analysis, visualisation and statistical testing in one environment.

---

## Part 3: Visualisation & Statistical Analysis

### 7. Data Visualisation
**Question:** Which chart would you use to show how obesity rates changed between 2011 and 2016? Why?

**Answer:**
I would use a line chart because I'm looking at how obesity rates change over time.

The years would be placed on the horizontal axis and the obesity rates on the vertical axis. Connecting the annual values with a line makes it easier to identify whether the rates are increasing, decreasing or staying relatively stable.

I actually used this approach in my project because I wanted to show the overall trend in adult obesity between 2011 and 2016.

The chart showed an increase in the unweighted mean obesity prevalence from approximately 27.59% in 2011 to 29.83% in 2016.

---

### 8. Relationship Analysis
**Question:** How would you investigate whether people with less physical activity tend to have higher obesity rates?

**Answer:**
I would start by comparing the physical inactivity and obesity data to see whether there is a pattern between the two variables.

I would use a scatterplot because both variables are numerical. This would allow me to see whether areas with higher physical inactivity estimates also tend to have higher obesity estimates.

I could then calculate Pearson's correlation coefficient to measure the direction and strength of the linear relationship.

In my project, I found a moderate positive correlation of approximately 0.58, with a p-value below 0.001.

This suggests that geographic areas with higher physical inactivity estimates tended to also have higher obesity estimates. However, I would be careful not to say that physical inactivity causes obesity based on this result alone.

---

### 9. Socioeconomic Factors
**Question:** How would you investigate whether household income is related to obesity rates?

**Answer:**
I would look at the obesity estimates across the different household income categories and compare the averages.

I could use a bar chart to make the differences between income groups easier to see.

I would also consider a statistical test if I wanted to investigate whether the observed differences were statistically significant.

In my project, I compared the lowest and highest income categories for 2016 using a paired-samples t-test. I chose this test because the estimates came from the same geographic areas, so the observations were matched.

The mean difference was approximately 7.81 percentage points, with higher obesity prevalence in the lowest income group.

This suggests an association between household income and obesity prevalence, but it doesn't mean that income alone explains the difference.

---

## Part 4: Stakeholder Communication & Behavioural Scenarios

### 10. Communication (Explaining Results to Non-Technical Stakeholders)
**Question:** Suppose your analysis shows that obesity rates are higher in some states than others. How would you explain this finding to someone without a data analytics background?

**Answer:**
I would avoid using too much technical language and explain the finding in terms of what it means.

For example, I would say that the data shows that some states have a higher proportion of adults living with obesity than others.

I would use a simple bar chart to show the differences and highlight the areas with the highest estimates.

I would also explain that these differences could be influenced by several factors, such as income, access to healthcare, food environments and opportunities for physical activity.

However, I wouldn't claim that my analysis has identified the exact reasons for the differences. I would explain that the findings help us identify areas that may need further investigation.
