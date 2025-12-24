````md
# 📘 Interview QnA Notes

## Overview
This preparation material covers essential topics for mid–senior **AI/ML and Data Science professionals**, particularly those specializing in **Business Intelligence (BI)** and data analytics platforms like **Power BI**.  
It focuses on **data modeling, advanced calculations using DAX, report optimization, data security, data integration, and presentation techniques**, which are crucial for building robust, performant, and user-friendly data solutions.

---

## Core Concepts to Know

### Data Modeling
- **Calculated Columns vs. Measures**

### DAX (Data Analysis Expressions)
- Syntax and common functions:
  - `SUM`, `SUMX`, `IF`, `COALESCE`
- Concepts:
  - Row context
  - Filter context

### Data Transformation & Cleaning
- Handling missing values:
  - Power Query
  - DAX functions like `IF`, `COALESCE`

### Report Interactivity & Filtering
- Filters:
  - Report-level
  - Page-level
  - Visual-level
- Slicers
- Groups
- Bookmarks
- Buttons
- Drill-through / Drill-down

### Performance Optimization
- Incremental Refresh vs. Scheduled Refresh
- Measures vs. Calculated Columns

### Data Security
- Row-Level Security (RLS)

### Data Integration
- Connecting multiple data sources

### Reporting & Visualization
- Key Performance Indicators (KPIs)
- Custom Visuals
- Dynamic Reports
- Publishing Reports

### Data Warehousing Concepts
- Slowly Changing Dimensions (SCD)
  - Type 1
  - Type 2

---

## Most Asked Interview Questions

### 1. What is the core difference between Calculated Columns and Measures in Power BI?

**Answer:**  
Calculated Columns are stored in the table and computed row-by-row during refresh, consuming memory. Measures are calculated dynamically at query time and are not stored, making them more efficient for large datasets.

---

### 2. Explain the importance of DAX in Power BI with an example.

**Answer:**  
DAX enables dynamic calculations and advanced analytics.

```DAX
Total Sales = SUMX(SalesTable, SalesTable[Price] * SalesTable[Quantity])
````

---

### 3. How do Filters, Slicers, and Groups contribute to analysis?

**Answer:**

* **Filters:** Hidden constraints at report/page/visual level
* **Slicers:** Visible interactive filters
* **Groups:** Combine related categories for cleaner analysis

---

### 4. Difference between `SUM` and `SUMX`?

**Answer:**

* `SUM`: Aggregates a single column
* `SUMX`: Iterates row-by-row and evaluates an expression

Use `SUMX` when calculations are required before aggregation.

---

### 5. How do you implement Row-Level Security (RLS)?

**Answer:**

1. Define roles in Power BI Desktop
2. Apply DAX filters (e.g., `Region = "North"`)
3. Publish to Power BI Service
4. Assign users to roles

---

### 6. Incremental Refresh vs. Scheduled Refresh

**Answer:**

* **Scheduled Refresh:** Reloads entire dataset
* **Incremental Refresh:** Loads only new or changed data

Incremental refresh is optimal for large datasets.

---

## Main Interview Questions & Answers

### Q1: Calculated Columns vs. Measures

**Answer:**
Calculated Columns are stored and static until refresh, consuming memory. Measures are computed dynamically and are more efficient for aggregation and performance.

---

### Q2: What is DAX and why is it critical?

**Answer:**
DAX enables advanced analytics and dynamic calculations across Power BI.

```DAX
Total Sales = SUMX(Sales, Sales[Price] * Sales[Quantity])
```

---

### Q3: Filters, Slicers, and Groups

**Answer:**

* **Filters:** Background rules
* **Slicers:** User-driven interaction
* **Groups:** Logical categorization

---

### Q4: `SUM` vs. `SUMX`

**Answer:**

* `SUM` works on a column
* `SUMX` works on a table and evaluates expressions per row

---

### Q5: Handling Missing Values

**Strategies:**

1. Replace with defaults using DAX (`IF`, `COALESCE`)
2. Filter blanks in visuals
3. Clean data in Power Query (preferred)

---

### Q6: KPIs in Power BI

**Steps:**

1. Create base measure
2. Define target
3. Add KPI visual
4. Configure indicator, target, and trend

---

### Q7: Role-Level Security (RLS)

**Implementation:**

1. Define roles in Desktop
2. Apply DAX filters
3. Test using *View as Role*
4. Publish and assign users in Service

---

### Q8: Connecting Multiple Data Sources

**Steps:**

1. Get Data
2. Choose connectors (Excel, SQL, Cloud, Web, etc.)
3. Transform data in Power Query
4. Create relationships

**Example:**
Excel (Sales) + SQL Server (Customers) + Google Analytics (Marketing)

---

### Q9: Bookmarks in Power BI

**Uses:**

* Switch report views
* Create navigation menus
* Reset filters
* Enable storytelling

---

### Q10: Incremental vs. Scheduled Refresh

**Analogy:**

* Scheduled: Replace entire book
* Incremental: Update latest chapter

---

### Q11: Slowly Changing Dimensions (SCD)

#### Type 1

* Overwrites old data
* No history preserved

#### Type 2

* Tracks history
* Uses effective dates and flags

---

### Q12: Making Reports Dynamic

**Techniques:**

* Slicers & Filters
* Bookmarks & Buttons
* Measure switching (`SWITCH`)
* Drill-through / Drill-down
* Parameters

---

### Q13: Publishing to Power BI Service

**Steps:**

1. Save `.pbix`
2. Publish from Desktop
3. Choose workspace
4. Configure refresh & permissions

---

### Q14: Freezing a Power BI Report

**Methods:**

1. Disable scheduled refresh
2. Disable visual interactions
3. Use Import mode instead of DirectQuery

---

### Q15: Custom Visuals in Power BI

**Use when:**

* Built-in visuals are insufficient
* Specialized needs (Word Cloud, Sankey, Bullet Chart, Network Graphs)

---

## Scenario-Based Questions

### Scenario 1: Slow Report Performance

**Optimization Steps:**

1. Replace calculated columns with measures
2. Optimize DAX
3. Simplify data model
4. Use incremental refresh
5. Optimize visuals

---

### Scenario 2: Regional Data Access Control

**Solution:**

* Implement RLS by region
* Disable visual interactions for global targets
* Optionally separate reports

---

### Scenario 3: Keyword Analysis in Customer Reviews

**Recommended Visual:**
**Word Cloud Custom Visual**

**Why:**

* High engagement
* Immediate insights
* Ideal for qualitative data

---

## Final Interview Tips

* Emphasize **trade-offs**
* Demonstrate strong **DAX proficiency**
* Highlight **data cleaning mindset**
* Address **security and performance**
* Focus on **interactive storytelling**
* Use **structured explanations** with examples and analogies

```
```
