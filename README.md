<img width="1410" height="146" alt="Student Performance Dashboard Infographic" src="https://github.com/user-attachments/assets/ad17d050-879a-47bc-93bb-2e5af1489ccb" />


# 🎓 Student Academic Performance Dashboard | Power BI

## 📌 Project Overview

The **Student Academic Performance Dashboard** is an interactive Power BI project designed to analyze students' academic performance, attendance, and behavior across different classes, sections, subjects, and terms.

This project demonstrates practical skills in data cleaning, data modeling, DAX calculations, data visualization, and interactive dashboard development.

## 🎯 Project Objectives

- Analyze student academic performance.
- Monitor student attendance.
- Understand student behavior patterns.
- Compare subject-wise and class-wise performance.
- Identify high, medium, and low-performing students.
- Build an interactive dashboard using Power BI.

## 📂 Dataset Description

The project uses four CSV datasets:

| Dataset | Columns |
|---|---|
| Students.csv | StudentID, Name, Gender, Class, Section |
| Scores.csv | StudentID, Subject, ExamType, Score, MaxScore, Term |
| Attendance.csv | StudentID, Date, Status (Present/Absent), Reason |
| Behavior.csv | StudentID, Date, BehaviorType, Notes |

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- Data Modeling
- CSV Datasets
- Data Visualization
## Dashboard 

<img width="990" height="553" alt="Power bi " src="https://github.com/user-attachments/assets/93db663d-4867-41d9-a076-91b6795a647e" />



## 🔄 Project Workflow

### 1. Data Modeling & Cleaning

- Load all four datasets.
- Create relationships between datasets.
- Clean column names.
- Correct data types.
- Replace nulls and missing values where appropriate.
- Prepare data for analysis.

### 2. DAX Measures & Calculations

Create the following calculated fields and measures:

| Measure | Purpose |
|---|---|
| % Score | Score / MaxScore |
| Average Score | Average score per subject |
| Attendance % | Calculate attendance percentage |
| Behavior Count | Count behavior by type |
| Performance Category | Categorize performance as High, Medium, or Low using SWITCH or IF |

### 3. Dashboard Visualizations

Create an interactive report using the following visuals:

| Visualization | Purpose |
|---|---|
| Bar Chart | Average scores by Subject and Class |
| Line Chart | Performance trend by Term |
| Donut Chart | Behavior types distribution |
| Table | Student-wise scores with conditional formatting |
| Card Visuals | Total Students, Average Attendance, Average Score |

**Conditional Formatting:**
- Green for scores above 80%.
- Red for scores below 40%.

### 4. Interactivity

- Slicers for Class.
- Slicers for Section.
- Slicers for Subject.
- Slicers for Term.
- Interactive report filtering.
- Drill-through functionality.

## 📊 Key Performance Indicators (KPIs)

The dashboard focuses on:

- Total Students
- Average Attendance
- Average Score
- Subject-wise Performance
- Student Performance Categories
- Behavior Distribution

## 📈 Skills Demonstrated

- Data Cleaning
- Data Transformation
- Data Modeling
- Table Relationships
- DAX Measures
- Calculated Columns
- Power BI Visualizations
- Conditional Formatting
- Interactive Slicers
- Drill-through
- Data Analysis
- Data Storytelling

## 📝 Evaluation Criteria

| Component | Marks |
|---|---:|
| Data Modeling & Cleaning | 10 |
| DAX Calculations | 10 |
| Visualizations & Storytelling | 15 |
| Slicers, Filters & Drill-through | 10 |
| Optional Features | 5 |
| **Total** | **50** |

## 🚀 Project Outcome

This project helps transform raw student information into meaningful insights through an interactive Power BI dashboard.

It provides a clear understanding of academic performance, attendance patterns, and student behavior.

## 👩‍💻 Author

**Mehta Hiteshi**

Power BI | Data Analytics | Dashboard Development

---

⭐ If you find this project useful, don't forget to give it a star!
