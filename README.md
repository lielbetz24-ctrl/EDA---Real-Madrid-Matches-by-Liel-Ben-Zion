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
   Overall conversion rates appeared similar (**`35.21%`** Home vs. **`33.70%`** Away), but stratifying by median `Opponent_Elo` (`1701.4`) revealed opposing effects: against weaker teams (`< median`), Home efficiency is higher (**`37.28%`** vs. **`32.67%`**, `+4.61` pp), whereas against stronger teams (`>= median`), **Away efficiency exceeds Home** (**`34.86%`** vs. **`32.80%`**, `-2.06` pp).
3. **The *"Remontada"* Effect Is Overwhelmingly a Home Phenomenon (`n = 943`):**
   When trailing at half-time (`n = 147`), Real Madrid turns the game into a win **`35.85%`** of the time at Home (`n = 53`) vs. only **`14.89%`** Away (`n = 94`)—a **`2.4×`** higher comeback win rate (`+20.96` pp)—and avoids defeat in **`58.49%`** of Home deficits vs. **`34.04%`** Away. From tied half-time states (`n = 351`), they win **`62.73%`** at Home vs. **`49.47%`** Away, while protecting **`91.91%`** of half-time leads (`409 / 445`).
4. **Surprising Finding — The *"Money-Time"* Dip Is Defensive, Not Offensive (`n = 943`):**
   Contrary to expectations, **`Money-Time (Apr–May)`** (`n = 206`) is Real Madrid's weakest regular-season stretch in both points (**`2.092`** vs. `2.202` in `Opening` and `2.226` in `Mid-Season`) and Goal Difference (**`+1.14`** vs. `+1.36` and `+1.34`). Scoring actually peaks in April–May (**`2.32`** goals/match), but goals conceded surge by **`+25.5%`** (**`1.18`** vs. `0.94` in both earlier periods).

### Highlight Visualizations

**Goal Difference Across Season Periods (`Money-Time` Defensive Dip):**
<img width="1488" height="571" alt="money_time_goal_diff" src="[https://github.com/user-attachments/assets/670e1109-3647-4675-86a2-c8e5ad3bed27](https://github.com/user-attachments/assets/670e1109-3647-4675-86a2-c8e5ad3bed27)" />

**Second-Half Comeback Analysis (Home vs. Away):**
<img width="1478" height="571" alt="comeback_analysis" src="[https://github.com/user-attachments/assets/563ee7e3-70e5-48ff-9267-1e0cc454ead4](https://github.com/user-attachments/assets/563ee7e3-70e5-48ff-9267-1e0cc454ead4)" />

---

## Repository Structure

```text
EDA---Real-Madrid-Matches-by-Liel-Ben-Zion/
├── README.md
├── EDA_Liel_Ben_Zion.ipynb
└── figures/
    ├── comeback_analysis.png
    └── money_time_goal_diff.png

# How to Run
1. Open the Notebook in Google Colab:
Upload EDA_Liel_Ben_Zion.ipynb to Google Colab (or open it directly from GitHub via File → Open notebook → GitHub).

2. Download and Load the Dataset:
Download the source file (Matches.csv) from Kaggle: Club Football Match Data (2000–2025), upload it to your Colab session (or mount Google Drive), and run the filtering cell (Division == 'SP1' and Real Madrid as Home or Away team).

3. Dependencies:
All required libraries (pandas, numpy, matplotlib, seaborn) come pre-installed in Google Colab—no extra pip install commands are needed. For local Jupyter execution, install them via:
pip install pandas numpy matplotlib seaborn
4. Run All Cells:
Click Runtime → Restart session and run all to reproduce all tables, figures, robustness checks, and manual statistics cleanly from top to bottom.

# Limitations
Missing Historical Data: The entire 2006/07 La Liga season is absent from the source Kaggle dataset (identified via a 466-day gap between 2006-05-16 and 2007-08-25), and in-game shot/discipline statistics are unavailable prior to 2005/06 (180 matches), restricting RQ1 and Section 7 to n = 763.

Lack of Event-Level & Contextual Granularity: The dataset records only match-level and half-time totals—without goal timestamps (preventing analysis of final-10-minute comebacks), shot quality (Expected Goals / xG), lineup rotations, live league standings, or Champions League fixture congestion.

Observational Scope (No Causality): All findings represent historical associations across 25 years of changing managers, squads, and tactical eras rather than proven causal effects, and cannot alone distinguish between competing explanations (such as fatigue vs. end-of-season dead rubbers) for the April–May defensive dip.
