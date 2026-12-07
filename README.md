# Real Madrid La Liga Match Analysis (2000–2025) — Exploratory Data Analysis

## Project Overview

This project presents a comprehensive Exploratory Data Analysis (EDA) of **Real Madrid's** performance in Spain's top football division (**La Liga / `SP1`**) across 25 years (`2000–2025`). Using the filtered Kaggle dataset [Club Football Match Data (2000–2025)](https://www.kaggle.com/datasets/adamgbor/club-football-match-data-2000-2025) (`943` Real Madrid matches), the analysis empirically tests three famous football narratives surrounding the club:

1. **RQ1 — Offensive Efficiency (`Conversion Rate`):** What is the relationship between Real Madrid's shots on target and goals scored, and does shooting conversion efficiency differ between Home and Away matches?
2. **RQ2 — The *"Remontada"* Comeback Effect:** When Real Madrid is trailing or tied at half-time, how often do they turn the match around to win at full-time—and is this comeback rate substantially higher at the Santiago Bernabéu than away from home?
3. **RQ3 — Season Homestretch (*"Money-Time"*):** Do Real Madrid's mean points per match and goal difference improve during the decisive spring months (`April–May`) compared to the opening stretch of the season (`August–October`)?

---

## Dataset Description

* **Source & Link:** Kaggle — [Club Football Match Data (2000–2025)](https://www.kaggle.com/datasets/adamgbor/club-football-match-data-2000-2025)
* **Dimensions:** Filtered to **`943` La Liga (`SP1`) matches** involving Real Madrid (`48` raw columns; cleaned to core match columns plus engineered Real Madrid–perspective features).
* **Subsets:** All **`943` matches** contain complete dates, scores, half-time results, and pre-match Elo ratings; **`763` matches** (from the `2005/06` season onward) contain complete in-game shot and discipline statistics (`has_match_stats == True`).

### Key Variables
* **Raw Core Variables:** `MatchDate`, `HomeTeam`, `AwayTeam`, `HomeElo`, `AwayElo`, `FTHome`, `FTAway`, `HTHome`, `HTAway`, `HomeTarget`, `AwayTarget`, `HomeFouls`, `AwayFouls`, `HomeYellow`, `AwayYellow`.
* **Engineered Variables:** `RM_Location` (`Home`/`Away`), `RM_Goals`, `RM_Conceded`, `RM_GoalDiff`, `RM_Target`, `RM_Points` (`3`/`1`/`0`), `RM_Result` (`Win`/`Draw`/`Loss`), `RM_HTResult` (`Leading`/`Tied`/`Trailing`), `Season_Period` (`Opening`, `Mid-Season`, `Money-Time`, `Off-Season`), `Opponent_Elo`, and `has_match_stats`.

---

## Tools and Libraries

* **Language & Environment:** Python 3, Google Colab (Jupyter Notebook)
* **Data Manipulation & Numerical Computing:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`

---

## Analysis

The notebook (`EDA_Liel_Ben_Zion.ipynb`) follows a structured end-to-end EDA workflow:

1. **Data Quality & Cleaning (Section 4):** Inspected missingness mechanisms (confirming historical structural missingness consistent with MAR), removed irrelevant betting/odds and zero-variance (`Division`) columns, verified zero duplicates or impossible scores, preserved pre-2005/06 matches via a `has_match_stats` flag instead of imputing, and identified a missing season (`2006/07`).
2. **Univariate & Outlier Analysis (Section 5):** Examined distributions of numerical and categorical variables, flagged rare categories (`Off-Season (Jun–Jul)`, `1.80%`), and compared three outlier detection methods (**IQR**, **Z-Score**, and **MAD**) on `RM_Goals` and `RM_Target`, verifying all flagged fixtures as valid extreme wins rather than errors.
3. **Bivariate & Subgroup Analysis (Section 6):** Measured numerical associations using **Pearson ($r$)** and **Spearman ($\rho$)** correlations with jittered scatter plots (`RM_Target` vs. `RM_Goals`; `RM_Fouls` vs. `RM_Yellow`), compared `RM_Points` and `RM_GoalDiff` across `Season_Period`, split shooting efficiency by Home vs. Away, and built a Half-Time to Full-Time transition matrix (`crosstab` + heatmap) for comeback rates.
4. **Robustness Testing (Section 7):** Stress-tested the Home offensive-advantage conclusion through two experiments: (a) removing `16` IQR attacking outliers, and (b) stratifying by median `Opponent_Elo` (`1701.4`).
5. **Manual Statistical Implementation (Section 8):** Implemented mean (`2.290562`), population variance (`2.558204`), and population standard deviation (`1.599439`) on `RM_Goals` from scratch using Python loops, contrasting population formulas (`/N`) against `pandas` default sample statistics (`ddof=1`, Bessel's correction: `2.560919`, `1.600287`) and verifying exact agreement at `ddof=0`.
6. **Insights & Decision Making (Section 9):** Synthesized key findings, evaluated competing explanations for the surprising "Money-Time" defensive drop, and formulated an actionable workload-management recommendation.

---

## Key Findings

1. **Home Attacking Dominance Is Driven by Shot Volume (`n = 763`):**
   Shots on target correlate consistently with goals (`Pearson r = 0.567`, `Spearman ρ = 0.550`). Real Madrid scores more at Home (**`2.72`** vs. **`2.01`** goals/match) primarily because of higher shot volume (**`7.73`** vs. **`5.96`** shots on target/match)—an advantage that holds robustly (**`+1.62` to `+1.80`** shots on target) even after removing outliers and across both opponent-strength tiers.
2. **Conversion Efficiency Reverses Against Strong Opponents (`n = 763`):**
   Overall conversion rates appeared similar (**`35.21%`** Home vs. **`33
