# Branch Conclusion

## Overview

The purpose of this branch was to expand the original NBA Three-Point Strategy Analyzer by comparing playoff teams against non-playoff teams. Instead of analyzing all 30 teams as one group, I separated them into two groups and compared their net three-point percentage differentials and win totals.

Using Python, Pandas, NumPy, and Matplotlib, I created a new scatterplot displaying all 30 teams with different colors for playoff and non-playoff teams. Each point was labeled with its team's abbreviation, and the graph included reference lines at 0.000 net three-point percentage differential and 41 wins. I also calculated the average wins, average net three-point percentage differential, and correlation for each group.

## Findings

The first major finding was the difference in average wins between the two groups. Playoff teams averaged 51.5 wins, while non-playoff teams averaged 29 wins. This established a clear difference in overall team success between the groups.

There was also a noticeable difference in net three-point percentage differential. Playoff teams averaged a positive differential of 0.007072, meaning they generally made three-pointers at a higher percentage than their opponents. Non-playoff teams averaged a negative differential of -0.008282, meaning their opponents generally shot a higher three-point percentage against them.

The graph also showed a noticeable pattern in the distribution of the teams. Most playoff teams appeared in the upper-right quadrant, indicating more than 41 wins and a positive net three-point percentage differential. Most non-playoff teams appeared in the lower-left quadrant, indicating fewer than 41 wins and a negative net differential.

The correlation calculations revealed another interesting difference between the groups. Playoff teams had a correlation of 0.190 between net three-point percentage differential and wins, while non-playoff teams had a correlation of 0.653. This suggests that net three-point percentage differential had a stronger relationship with wins among non-playoff teams than among playoff teams.

Overall, the results suggest that three-point shooting efficiency is related to team success, particularly when comparing teams that did not qualify for the playoffs. However, correlation does not establish causation, and these results do not prove that improving three-point percentage alone will lead to more wins.

## Final Thoughts

This branch expanded the original project by introducing a comparison between playoff and non-playoff teams. I was able to build on the original data-processing and visualization work while learning how to separate Pandas DataFrames using .isin(), label individual points on a scatterplot, and calculate correlations for separate groups.

The most interesting finding was that playoff teams generally had a positive net three-point percentage differential, while non-playoff teams generally had a negative net differential. I also found that the relationship between net three-point percentage differential and wins was much stronger among non-playoff teams.

Overall, this branch provided another perspective on the relationship between three-point efficiency and NBA team success. It also gives the original project a stronger foundation for future improvements and a potential Version 2.0.

## Visualization

The following scatterplot compares playoff and non-playoff teams using net three-point percentage differential and total wins.

![Playoff vs. Non-Playoff Net 3P% Scatterplot](comparisons/playoff_net_3P_pct_scatterplot.png)
