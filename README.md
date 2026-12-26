# Batalha da Grade - 2026 Recap

## Overview

This project analyzes the 2026 season of Batalha da Grade (BDG), an independent freestyle rap battle competition based in Vitória de Santo Antão, Pernambuco, Brazil.

The project was developed to support the BDG Recap 2026, an annual retrospective inspired by Spotify Wrapped. The analysis focuses on competition results, MC performance and geographic representation throughout the season.

## Objectives

- Assess the quality of the original dataset.
- Prepare the data for statistical analysis.
- Calculate individual and team performance metrics.
- Identify recurring matchups and season records.
- Analyze participant distribution by city and state.
- Present the main findings through data visualization.

## Dataset

The data was collected by the Batalha da Grade organizing team using Google Sheets and exported as an Excel file.

The dataset contains three main tables:

| Table | Description |
|---|---|
| Events | Event dates and categories. |
| Battles | Participants, tournament stages, scores and results. |
| Participants | MC names, gender and geographic information. |

### Dataset Overview

| Metric | Value |
|---|---:|
| Total events | 19 |
| Regular events | 15 |
| Special events | 4 |
| Individual battles | 187 |
| Duo battles | 15 |
| Trio battles | 11 |
| Total battles | 213 |
| Recorded rounds | 525 |
| Identified participants | 70 |
| Identified cities | 13 |
| States | 4 |

## Technologies

- Python
- Pandas
- NumPy
- Openpyxl
- Matplotlib
- Seaborn
- Jupyter Notebook

## Methodology

The analysis is divided into three stages:

### 1. Data Validation

- Check for missing values and duplicate records.
- Identify inconsistencies in battle results.
- Verify participant records across tables.

### 2. Data Preparation

- Standardize column names and data types.
- Handle missing values.
- Restructure battle records for individual performance analysis.
- Export processed datasets.

### 3. Exploratory Data Analysis (EDA)

- General season statistics.
- MC performance and rankings.
- Head-to-head records.
- Winning streaks and round statistics.
- Geographic representation.

Individual performance metrics include results from individual, duo and trio battles. In team battles, each participant receives the result of their team.

Win rate rankings are restricted to MCs who participated in at least three events and eight battles.

Additional calculation rules and tiebreakers will be documented in `docs/methodology.md`.

## Key Findings

- Drax won 9 of the 19 events held in 2026.
- Jovem RC participated in all 19 events.
- Drax recorded the highest eligible win rate (81.25%).
- The longest winning streak was 10 consecutive battles, achieved by Drax.
- Participants came from 13 identified cities across four Brazilian states.
- Lety became the first female MC to win a Batalha da Grade event.

## Repository Structure

```text
bdg-recap-2026/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_validation.ipynb
│   ├── 02_data_preparation.ipynb
│   └── 03_exploratory_analysis.ipynb
│
├── outputs/
│   ├── figures/
│   ├── rankings/
│   └── recap/
│
├── docs/
│   ├── data_dictionary.md
│   └── methodology.md
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Data Limitations

Some battle records contain missing scores or unidentified participants. A few participants have their state recorded but not their city.

Missing values are handled according to the requirements of each metric without introducing unverified information.

The scope of this project is limited to the 2026 season.

## Final Deliverable

The final deliverable is the BDG Recap 2026, an Instagram carousel presenting the main findings of the analysis.

## Acknowledgements

Thanks to the Batalha da Grade organizing team for collecting and maintaining the data used in this project.