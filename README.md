# nba-wingspan-ml
Python ML project testing whether NBA wingspan advantage predicts performance beyond height and position. Compares 40 linear regression and random forest models (scikit-learn) on 381 players; wingspan significantly predicts shot blocking (p &lt; 0.001).
[README.md](https://github.com/user-attachments/files/36565218/README.md)
# NBA Wingspan and Performance: Machine Learning Project

Does an NBA player's **wingspan advantage** (wingspan minus height) predict performance beyond what height and position already tell us?

Final project for *Computational Methods for AI Systems* (University of Virginia, Fall 2026), built by a 4-person team. I led the statistical modeling.

## Data
- SCORE Network NBA Wingspan & Performance dataset (`nba_wingspan_performance_2025.csv`, 2024–25 season), 419 players
- After cleaning and a 250-minute minimum: **381 players**
- Outcomes: blocks, steals, defensive rating, effective FG%, offensive rating (per 100 possessions)

## Methods
- Python: pandas, NumPy, scikit-learn, SciPy, seaborn
- **40 models**: 4 linear regressions and 4 random forests for each of 5 outcomes
- Stratified 80/20 train/test split, 5-fold cross-validation
- Nested F-tests with Holm correction, 95% confidence intervals, and sensitivity checks

## Key results
- Wingspan advantage **significantly predicts shot blocking** beyond height and position (F = 29.95, p < 0.001), and the result held in every robustness check
- Best block model: **test R² = 0.58**
- Linear regression beat random forests on all 5 outcomes
- Little to no relationship with offensive performance

## How to run
Open `SYS2201_NBA_Performance_Project_Gabe_O'Toole.ipynb` in Jupyter or Google Colab and run all cells. The data file goes in `data/nba_wingspan_performance_2025.csv`.

## Team
George Firebaugh (EDA and visualization), Gabe O'Toole (statistical modeling), Luke Raffo (machine learning), Alden Nisi (data and integration)
