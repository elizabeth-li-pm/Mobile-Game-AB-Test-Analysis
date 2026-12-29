# Mobile Game A/B Test Analysis (Cookie Cats)

A/B test analysis on mobile game player retention, using hypothesis testing (chi-square test, confidence intervals) to evaluate the business impact of moving a progression gate from level 30 to level 40.

**Author:** Elizabeth Li | MS Marketing Analytics, Simon Business School, University of Rochester

## Recommendation

**Keep the first gate at level 30.** Moving it to level 40 lowered 7-day retention by about 0.8 percentage points, and the result is statistically significant. The main limitation is that the data has no revenue information, so monetization should be checked before a final decision.

## Business Question

Cookie Cats is a mobile puzzle game. At certain points, a "gate" forces players to wait or pay before continuing. The product team asks: **should the first gate sit at level 30 or level 40, if the goal is to keep more players coming back?**

New players were randomly assigned to one of two versions:

- **Control (gate_30):** first gate at level 30
- **Treatment (gate_40):** first gate at level 40

## Hypotheses

For each retention metric (D1 and D7):

- **H0:** The gate position has no effect on retention. The retention rate is the same in both groups.
- **H1:** The gate position affects retention. The retention rates differ between groups (two-sided).

**Primary metric:** 7-day retention (retention_7)
**Secondary metric:** 1-day retention (retention_1)

## Dataset

Source: Cookie Cats mobile game A/B test dataset (Kaggle). 90,189 players, one row per player. No missing values and no duplicated player IDs.

| Column | Description |
|---|---|
| userid | Unique player ID |
| version | Experiment group: gate_30 (control) or gate_40 (treatment) |
| sum_gamerounds | Number of game rounds played in the first 14 days after install |
| retention_1 | Whether the player came back 1 day after install |
| retention_7 | Whether the player came back 7 days after install |

## Key Findings

1. **The experiment setup was sound, with one minor note.** Players were split almost evenly between gate_30 (44,700) and gate_40 (45,489). A sample ratio check gave p = 0.009, which is above the 0.001 threshold typically used to flag assignment problems, so I treated it as a minor imbalance and proceeded.

2. **Moving the gate to level 40 reduced 7-day retention.** 7-day retention was 19.0% for gate_30 and 18.2% for gate_40, a drop of 0.82 percentage points (4.3% relative). The difference is statistically significant (chi-square p = 0.0016; 95% CI: -1.33 to -0.31 percentage points) and holds after a Bonferroni correction for two metrics. The 1-day retention difference (-0.59 pp) was not significant (p = 0.074), but the test could only reliably detect differences of about 0.9 pp, so a small effect cannot be ruled out.

3. **Recommendation: keep the gate at level 30.** Even the most optimistic end of the confidence interval shows a decrease in retention, so there is no evidence supporting a move to level 40.

## Results Summary

| Metric | gate_30 | gate_40 | Difference | p-value | 95% CI (pp) |
|---|---|---|---|---|---|
| 1-day retention | 44.82% | 44.23% | -0.59 pp | 0.074 | [-1.24, 0.06] |
| 7-day retention | 19.02% | 18.20% | -0.82 pp | 0.0016 | [-1.33, -0.31] |

## Limitations and Next Steps

- **No revenue data.** Gates also drive in-app purchases, so a decision should also consider monetization.
- **Power.** With about 45,000 players per group, the test can reliably detect a 7-day retention change of roughly 0.7 pp or more. Detecting a 0.3 pp change would need about 267,000 players per group.
- **Minor sample ratio imbalance** (p = 0.009), noted but not considered a sign of a broken experiment.
- **Next steps:** check engagement (game rounds played) and revenue, and confirm the result holds over a longer retention window.

## Methods

Python (pandas, scipy, statsmodels). Sample ratio check, chi-square test of independence for retention rates, 95% confidence intervals for the difference in proportions, Bonferroni correction, and power / sample size analysis.

## Project Structure

```
data/raw/        Original dataset (unmodified)
notebooks/       Analysis notebook
README.md        This file
```
