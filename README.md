# Predicting NBA Game Outcomes with Logistic Regression

**Question.** This project asks how well the winner of an NBA game can be predicted from each team's season averages up to that date, and which statistics matter most.

**Data.** The data is the 2024-25 regular-season game log of all 30 teams (82 games each), read from a workbook named `2024-2025.xlsx` with one sheet per team. The workbook is not included here because Basketball Reference limits redistribution of its data.

**Method.** I fit a logistic regression on the difference between the two teams' prior averages (shooting, turnovers, rebounds, score differential and so on) plus home advantage. Only games played before the one being predicted are used, and each team's first 5 games are skipped. Models are validated leave-one-team-out: train on 29 teams, test on the 30th, and average over all 30.

**Headline result.** The best model reaches **66.9% mean out-of-sample accuracy** (standard deviation 8.4 points across teams), compared with 65.2% using score differential alone. It uses 3P%, FG%, turnovers, blocks, score differential and home advantage.

**Limitations.**
- The best feature set was picked from 511 combinations using the same folds that score it, so 66.9% is slightly optimistic.
- Every game appears once for each team, so the opponent's row for a held-out team's game can be in the training set.
- The folds split by team, not by time, so this is not a test of forecasting future games.
- The data covers one season and ignores injuries, fatigue, trades and pace of play.

**Packages:** Python 3.13 with pandas, numpy, scikit-learn, scipy, matplotlib, adjustText and openpyxl (plus Jupyter).

**Data source:** [Basketball Reference](https://www.basketball-reference.com) team game logs, downloaded as Excel files and combined into one workbook; no scraping code was used.

## Run it

```
pip install pandas numpy scikit-learn scipy matplotlib adjustText openpyxl jupyter
jupyter notebook logistic_regression.ipynb
```

The saved outputs can be read without running anything. To rerun the notebook you need to build `2024-2025.xlsx` yourself, following Basketball Reference's [terms of use](https://www.sports-reference.com/termsofuse.html):

1. For each team, get the 2024-25 regular-season game log from its Basketball Reference page.
2. Put each log on its own sheet, named by team nickname as in the notebook (`Hawks`, `76ers`, `Trailblazers`, ...).
3. Keep the two header rows (`Score` / `Team` / `Opponent` above the stat names), the 82 games in date order, and the season-total row at the bottom. The home/away column (`@` for away games) must be named `H`.
4. Save the workbook next to the notebook and choose **Restart & Run All**. It takes about 3 minutes.
