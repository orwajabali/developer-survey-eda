# 👨‍💻 Developer Landscape Analysis — Stack Overflow Survey EDA

Exploratory data analysis on **64,461 developer survey responses** to uncover workforce trends across gender, education, salary, and employment — producing actionable insights on the global developer ecosystem.

---

## 🎯 What This Project Does

> *"What does the global developer workforce actually look like — and what drives salary, career path, and job satisfaction?"*

Cleans, transforms, and analyzes a large-scale real-world survey dataset to answer concrete questions about developer demographics and career patterns.

---

## 🔬 Analysis Highlights

**Demographics & Representation**
- Gender distribution across respondents: 93% men, 6% women
- Education level breakdown — 50%+ hold a bachelor's degree
- Salary distribution by gender across 7 salary bands (0–50k → 300k+)

**Education vs. Perception**
- Compared how developers *with* vs. *without* a college degree perceive the importance of formal education
- Found meaningful attitudinal differences: non-degree holders rate formal education higher in importance

**Employment Segmentation**
- Engineered a new `EmploymentType` feature: **Enthusiast** (students/job seekers) vs. **Professional** (employed) vs. **Other**
- Compared coding habits, work hours, and language preferences across segments

**Data Quality & Preprocessing**
- Merged two split CSV files into a unified dataset
- Resolved mixed-type columns (`Age1stCode`, `YearsCode`, `YearsCodePro`) masked as strings
- Removed demographic outliers (Age > 100, WorkWeekHrs > 140)
- Standardized gender categories; handled multi-select responses

---

## 💡 Key Findings

> - Men dominate across all salary bands, but the gap narrows significantly at advanced degree levels
> - Developers who started coding before age 18 show ~4 more years of professional experience on average
> - Job satisfaction correlates more strongly with remote work options than with salary band

---

## 🛠️ Tech Stack

`Python` · `pandas` · `NumPy` · `Matplotlib` · `Seaborn`

---

## 📁 Key Files

| File | Description |
|---|---|
| `developer-survey-eda.ipynb` | Full analysis — preprocessing, EDA, visualizations, insights |
| `survey_results_public_1.csv` + `_2.csv` | Raw survey data (split) — merged in notebook |
| `survey_results_schema.csv` | Question codebook — maps column names to full questions |

> Dataset source: [Stack Overflow Annual Developer Survey](https://survey.stackoverflow.co/)

---

## 📊 Scale

| Metric | Value |
|---|---|
| Respondents | 64,461 developers |
| Features analyzed | 20 (subset of 61 total) |
| Countries covered | Global |
| Outliers removed | Age outside [8–100], WorkWeekHrs > 140 |
