# Passing Networks and Graphical Models: Argentina at the 2022 World Cup

**Charles Pace and Alexander Weiss** | December 2026

How did Argentina move the ball on its way to winning the World Cup, and how did that vary with the score? We analyzed 3,939 completed passes across seven matches using StatsBomb open data and R.

📄 [Read the full report](report.pdf)

## Methods

- **Heatmaps** of pass origins by match and score state
- **Passing networks** based on average position and formation, with density, clustering, path length, degree and betweenness
- **Directed graphical models** predicting the recipient's role, evaluated with leave-one-match-out cross-validation
- **Gaussian graphical model** (graphical lasso) of passing activity across six position groups

## Key Findings

- Argentina's passing network was denser than its opponent's in 5 of 7 matches, though higher density did not always mean winning.
- Messi, Otamendi and Enzo Fernández had the highest betweenness, making them the main connectors.
- Adding score state did not improve out-of-sample prediction (log loss 1.560 with it, 1.535 without).
- Center backs and defensive/central midfielders had the strongest partial correlation (0.36).

## Limitations

The analysis covers one team and seven matches. All passes made while trailing came from the Saudi Arabia match. Results are exploratory and do not establish causation.

## Data

[StatsBomb Open Data](https://github.com/statsbomb/open-data)
