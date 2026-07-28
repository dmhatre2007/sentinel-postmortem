# Hedge quality — delta before/after rebalance — illustrative simulation (abridged)

Net delta normalized to position risk. Restoration targets a small residual,
never exact zero (see README, "The one piece of engineering worth keeping").

| # | day | delta before (norm) | delta after (norm) | drift removed |
|---|---|---|---|---|
| 1 | D+1  | +0.349 | +0.117 | 0.232 |
| 2 | D+2  | +0.667 | +0.141 | 0.526 |
| 3 | D+3  | +0.567 | +0.155 | 0.412 |
| 4 | D+21 | +0.185 | +0.092 | 0.093 |
| 5 | D+45 | −0.209 | −0.100 | 0.109 |
| 6 | D+47 | +0.201 | +0.100 | 0.101 |

*Abridged sample of the events plotted in Fig 3.*
