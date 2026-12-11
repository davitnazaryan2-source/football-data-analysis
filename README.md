# Football analytics across matches and seasons

How often do teams in good form win their next league match? Teams that earned 12–15 points in their previous five games won **55.3%** of the time. Teams that earned 0–3 points won **28.3%** of the time.

[View the analysis notebook](./Football_Analysis_HY_Colab%281%29.ipynb) · [Download the data](https://www.kaggle.com/datasets/davidcariboo/player-scores) · [Run the notebook](#run-the-notebook)

This Python notebook uses pandas, NumPy and Matplotlib for exploratory data analysis and feature engineering. It covers team form, scoring, player performance per 90 minutes and transfer fees. The explanations and chart labels are in Armenian.

## Recent form and the next result

| Points in the previous five league matches | Team observations | Next-match win rate |
|---|---:|---:|
| 0–3 | 17,681 | 28.3% |
| 4–7 | 46,743 | 33.5% |
| 8–11 | 31,242 | 42.1% |
| 12–15 | 11,568 | 55.3% |

The comparison covers **107,234 team observations** from the domestic leagues. Each match can contribute one observation per team, starting with each club’s sixth game in the same league and season. The notebook shifts points by one game before summing them, so `points_prev5` excludes the current result.

The win rates differ by **27 percentage points**. Stronger teams may win more often throughout the season. The comparison does not account for opponent strength or home advantage, so it cannot establish that recent wins cause future wins.

## Other findings

- **Scoring.** The 63,382 domestic league matches averaged 2.74 goals. Home teams won 44.3% of those matches.
- **Player performance.** Among players with at least 450 minutes for a club in a league season, forwards scored 0.31 goals per 90 minutes and defenders scored 0.04. Each rate uses the position’s total goals and minutes.
- **Transfer fees.** Through 6 July 2026, 35.2% of transfers had an unknown fee. Among known positive fees, the median was €1.50 million and the largest 10% accounted for 57.1% of spending.

## From raw data to four tables

The notebook profiles 7,497,433 rows across 12 CSV files in batches of 100,000. It checks for missing and duplicate keys, standardizes dates and numeric fields, and verifies team IDs and scores against match records.

| Output DataFrame | One row represents | Rows | Selected features |
|---|---|---:|---|
| `match_features` | A match in any competition | 88,958 | Total goals, home goal difference, result |
| `team_match_features` | A team in a domestic league match | 126,764 | Points in the previous five games, days since the previous league game |
| `player_season_features` | A player at one club in one league and season | 96,093 | Goals and assists per 90, age at first appearance, prior market value |
| `transfer_features` | A transfer | 175,165 | Fee status, fee-to-value ratio, flag for dates after the last match |

**Coverage matters.** Only 56,049 of the 63,382 domestic league games have player appearance records. The player table summarizes 1,606,102 appearances from those games. It uses the latest valuation strictly before each player’s first observed appearance for that club, league and season. Same-day valuations are excluded because their publication times are unknown.

All **19 validation checks** passed in the saved run. They include checks for duplicate keys, agreement between team and match scores, preservation of minutes, goals and assists, and independent recalculation of a sample of form and valuation features.

## Run the notebook

### 1. Get the data

Download and extract [Football Data from Transfermarkt on Kaggle](https://www.kaggle.com/datasets/davidcariboo/player-scores). The [dataset documentation](https://github.com/dcaribou/transfermarkt-datasets) explains how the tables connect. Keep all 12 CSV files together in one folder.

| Data | Required files |
|---|---|
| Teams and competitions | `countries.csv`, `competitions.csv`, `clubs.csv`, `national_teams.csv` |
| Matches | `games.csv`, `club_games.csv`, `game_events.csv`, `game_lineups.csv` |
| Players and transfers | `players.csv`, `appearances.csv`, `player_valuations.csv`, `transfers.csv` |

The figures above come from the notebook’s saved outputs. Match dates span 9 June 2006 to 6 July 2026. Other dataset versions may produce different results.

### 2. Choose an environment

**Google Colab**

1. Put the extracted CSV files directly in `My Drive/football_data/`.
2. Upload the notebook to [Google Colab](https://colab.research.google.com/). Leave `USE_GOOGLE_DRIVE = True` in the first code cell.
3. Run all cells in order and authorize Google Drive access when prompted.

**Local JupyterLab**

In a Python 3.13 environment, open a terminal in the notebook folder. Install JupyterLab and the analysis libraries, then start JupyterLab.

```bash
python -m pip install jupyterlab pandas==2.2.3 numpy==2.4.6 matplotlib==3.10.0
python -m jupyterlab
```

Place the CSV files in a `data/` folder beside the notebook. In the first code cell, change the two settings below, then run all cells in order.

```python
USE_GOOGLE_DRIVE = False
DATA_FOLDER = Path("data")
```

### 3. Explore or export the results

The final cell stores the four DataFrames in the `outputs` dictionary. Run this in a new cell to save them in the current working directory.

```python
for name, table in outputs.items():
    table.to_csv(f"{name}.csv", index=False, encoding="utf-8-sig")
```
