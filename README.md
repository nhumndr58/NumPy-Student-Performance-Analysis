# NumPy Student Performance Analysis

A hands-on NumPy practice project analyzing exam performance data for 500 students — covering core array operations, descriptive statistics, percentiles, correlation analysis, and automated grade/division assignment.

## 📊 Overview

This project uses `student_data.csv` (500 students: Math, Science, and English scores plus study hours) to practice NumPy fundamentals, then builds on that analysis to compute total/average scores, assign letter grades and divisions, and export the results to `student_results.csv`.

## 🔍 Key Findings

- **Average scores:** Math 63.60, Science 63.84, English 64.86
- **117 students** scored above 80 in English; **117** in Math; **139** in Science
- **163 students** studied more than 7 hours/day
- **Correlation between hours studied and scores was very weak** (Math: -0.04, English: -0.02, Science: 0.02) — study time alone didn't predict performance in this dataset
- **Grade distribution:** A+ (4), A (41), B (114), C (165), D (118), F (58)
- **Division distribution:** Distinction (90), First Division (234), Second Division (150), Third Division (26)

## 🛠️ Tools & Libraries

- Python
- NumPy
- Pandas

## 📁 Contents

- `student_data.csv` — raw dataset (500 students, 6 columns)
- `student_results.csv` — processed output with Total/Average Score, Result, Grade, Division, and GPA
- `numphy_learn.ipynb` — full notebook: array operations, statistics, percentiles, correlation analysis, and grade computation

## 📈 Analysis Includes

- Converting DataFrame columns to NumPy arrays
- Descriptive statistics (mean, median, std dev, min/max) per subject
- Conditional filtering (e.g., students scoring above 80, students studying 7+ hours)
- 2D array operations with `column_stack` and axis-wise averaging
- Array reshaping
- Percentile analysis (25th/50th/75th) per subject
- Correlation analysis between study hours and scores
- Automated grade (A+ to F) and division (Distinction to Third Division) assignment

## 🚀 How to Run

```bash
pip install pandas numpy jupyter
jupyter notebook numphy_learn.ipynb
```

