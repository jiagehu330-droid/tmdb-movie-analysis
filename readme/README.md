# 🎬 TMDb 5000 Movie Data Analysis

## 📘 Table of Contents
1. [Project Overview](#project-overview)  
2. [Folder Structure](#folder-structure)  
3. [Business Objectives](#business-objectives)  
4. [Data Preparation](#data-preparation)  
5. [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)  
6. [Regression & Statistical Testing](#regression--statistical-testing)  
7. [Visualization (Tableau)](#visualization-tableau)  
8. [Tools & Libraries](#tools--libraries)  
9. [Team & Credits](#team--credits)  

---

## 🧠 Project Overview
This project analyzes over **4,800 movies** from the **TMDb 5000 dataset** (via Kaggle) to explore key drivers of box-office revenue and audience engagement.  
It follows the **ISE 521** course structure at USC, covering:
- **Data Cleaning & Feature Engineering**
- **Exploratory Data Analysis (EDA)**
- **Statistical Hypothesis Testing**
- **Visualization & Dashboard Design**

Final deliverables include Jupyter notebooks for all analytical stages and an interactive dashboard built in **Tableau**.

---

## 📂 Folder Structure

```
tmdb-movie-analysis/
│
├── data/
│   ├── data-raw/              # Original CSV files: movies.csv, credits.csv
│   └── data-processed/        # Cleaned integrated dataset (tmdb_integrated_clean.csv)
│
├── notebooks/
│   ├── Data Preparation.ipynb # Data cleaning, feature extraction, integration
│   ├── EDA.ipynb              # Univariate, bivariate, multivariate analysis
│   └── regression.ipynb       # OLS regression & hypothesis testing
│
├── report/                    # Final PowerPoint, screenshots, written report
│
├── tableau/                   # Tableau workbook (.twbx) & exported visuals
│
└── readme/                    # README and supporting documentation
```

---

## 🎯 Business Objectives
1. Identify **financial and non-financial** factors driving movie revenue.  
2. Compare performance differences across **genres, decades, and directors**.  
3. Evaluate **seasonal release patterns** (summer vs. winter).  
4. Build an interactive dashboard for visualization and insights presentation.

---

## 🧹 Data Preparation
**Source files:**  
- `movies.csv` — 20 variables including budget, revenue, popularity, release info  
- `credits.csv` — cast and crew (JSON format)

**Processing pipeline:**
- Convert IDs, dates, and numeric fields; clean invalid values.  
- Parse JSON fields for `main_genre`, `director`, and top 3 actors.  
- Merge datasets on movie `id`.  
- Add engineered features:
  - `decade`, `season`, `is_summer`, `is_winter`
  - Director dummies: `is_clint_eastwood`, `is_martin_scorsese`
  - Inflation-adjusted revenue: `revenue_constant_2024`

Output: `data/data-processed/tmdb_integrated_clean.csv`

---

## 📊 Exploratory Data Analysis (EDA)
**Univariate analysis:**  
- Financial variables (budget, revenue) show strong right-skewness.  
- Runtime follows a near-normal distribution (~100–110 min).  
- Drama, Comedy, and Action are the top three genres.  

**Bivariate & multivariate:**  
- Budget–Revenue correlation ≈ 0.6 (strongest link).  
- Adventure and Animation genres dominate top revenue medians.  
- Seasonal and decade effects analyzed via scatterplots & line charts.

---

## 📈 Regression & Statistical Testing
**OLS Model**
- Dependent variable: `revenue_constant_2024`  
- Predictors: budget, ratings, popularity, genre, season, runtime  
- **R² ≈ 0.57** — strong explanatory power  
- Budget and popularity have the largest coefficients.

**Hypothesis Tests**
| Test | Method | Result | Interpretation |
|------|---------|---------|----------------|
| Genre revenue difference | One-way ANOVA | p < 0.001 | Significant difference |
| 1970s vs 1980s | Welch t-test | p = 0.009 | 1970s > 1980s |
| Eastwood vs Scorsese | Welch t-test | p = 0.858 | No significant difference |
| Summer vs Winter releases | z-test | p = 0.0037 | Summer releases dominate |

---

## 📊 Visualization (Tableau)
Two-page interactive dashboard:
- **Page 1: Overview & Key Metrics**  
  KPIs, revenue vs. budget scatter, genre bar chart, annual trend.  
- **Page 2: Movie Details & Comparisons**  
  Searchable movie table, detail card, revenue vs. rating plots.

Dashboard file: `/tableau/TMDb_Movie_Analysis.twbx`

---

## ⚙️ Tools & Libraries
| Category | Tools |
|-----------|-------|
| Data Processing | Python (pandas, numpy, json, datetime) |
| Visualization | Tableau, matplotlib |
| Statistics | statsmodels, scipy |
| Documentation | PowerPoint, Markdown |
| Source | Kaggle – TMDb 5000 Movie Dataset |

---

## 👥 Team & Credits
**Team Members**  
- Data Preparation: Qingzhao Xie  
- EDA & Statistical Analysis: Jiage Hu  
- Visualization & Dashboard: Ruimeng Du  

**Instructor:**  
Dr. Bruce Wilcox — *ISE 521: Foundations of Data Analytics, USC Viterbi School of Engineering*

---

✅ *For full presentation slides and demo video, see the `report/` folder.*
