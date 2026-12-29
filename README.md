# Mobile Game A/B Test Analysis (Cookie Cats)

A/B test analysis on mobile game player retention, using hypothesis testing (chi-square test, confidence intervals) to evaluate the business impact of moving a progression gate from level 30 to level 40.

**Author:** Elizabeth Li | MS Marketing Analytics, Simon Business School, University of Rochester

## Project Status: In Progress

| Stage | Status |
|---|---|
| Business question and hypotheses | In progress |
| Data checks (sample balance, data quality) | Not started |
| Hypothesis testing (D1 and D7 retention) | Not started |
| Business recommendation | Not started |

## Business Question

Cookie Cats is a mobile puzzle game. At certain points, a "gate" forces players to wait or pay before continuing. The product team asks: **should the first gate sit at level 30 or level 40, if the goal is to keep more players coming back?**

New players were randomly assigned to one of two versions:

- **Control (gate_30):** first gate at level 30
- **Treatment (gate_40):** first gate at level 40

## Hypotheses

For each retention metric (D1 and D7):

- **H0:** The gate position has no effect on retention. The retention rate is the same in both groups.
- **H1:** The gate position affects retention. The retention rates differ between groups.

**Primary metric:** 7-day retention (retention_7)
**Secondary metrics:** 1-day retention (retention_1), total game rounds played (sum_gamerounds)

## Dataset

Source: Cookie Cats mobile game A/B test dataset (Kaggle). 90,189 players, one row per player.

| Column | Description |
|---|---|
| userid | Unique player ID |
| version | Experiment group: gate_30 (control) or gate_40 (treatment) |
| sum_gamerounds | Number of game rounds played in the first 14 days after install |
| retention_1 | Whether the player came back 1 day after install |
| retention_7 | Whether the player came back 7 days after install |

## Methods

Python (pandas, scipy, statsmodels), hypothesis testing for proportions, confidence intervals, sample ratio check.

## Project Structure

```
data/raw/        Original dataset (unmodified)
notebooks/       Analysis notebooks
README.md        This file
```
