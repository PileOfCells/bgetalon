# Étalon data files

Published under the CC BY 4.0 licence, https://bgetalon.org/. Scores are in **points per game** (the site shows points per 100 games). A setting is written `engine:setting`, for example `gnubg:2ply`; `gnubg:2ply` is the zero of the scale. A **pair** is two games with the same dice, the engines swapping sides. In the yes/no columns, 1 means yes and 0 means no.

## players.csv, one row per setting

| Column | Meaning |
| --- | --- |
| player | engine and setting |
| strength_points_per_game | strength from the model fitted to all matches, against gnubg:2ply |
| ci95_low, ci95_high | 95% interval of this strength (bootstrap over the pairs) |
| ms_per_decision | mean CPU time per decision, in milliseconds, one core, idle machine: the published time |
| median_ms | median of the same measurement |
| checker_play_ms, cube_offer_ms, cube_take_ms | mean time of a checker play, of a decision to double or not, of a decision to take or pass |
| sampling_se_ms | standard error of the mean due to the choice of the 2,000 decisions |
| load_ms_mean, load_ms_min, load_ms_max, load_measures | the same time on a busy machine: mean, lowest and highest measurements, number of measurements |
| load_rest_ms | time on an idle machine measured over the same days as the previous columns, to compare them with |
| frontier | on the Pareto frontier, all versions counted |
| older | version replaced by a newer one |

## matches.csv, one row per match

| Column | Meaning |
| --- | --- |
| a, b | the two settings; scores are from the side of a |
| phase | A: against gnubg:2ply; B: between neighbours in the ranking; C: added or extended for more precision |
| pairs | pairs of games played |
| primary, control | the two reference engines used to remove the luck |
| adjusted, adjusted_se, half_width | score with the luck removed (primary reference), its standard error, half-width of its 95% interval |
| raw, raw_se | score as played, and its standard error |
| raw_minus_adjusted, raw_minus_adjusted_se, raw_concordant | difference between the two scores, its standard error, and whether it is compatible with zero at 95% |
| control_adjusted | score with the luck removed by the control reference |
| references_difference, references_difference_se, references_concordant | primary minus control, its standard error, and whether it is compatible with zero at 95% |
| stopped | the match reached its target precision |

## Other files

- `analysis.json`: the whole analysis: matches, strengths, 95% intervals, and the interval of the difference between any two settings.
- `play.json`: for each setting, the 15 opening moves and its habits against gnubg:2ply, each with its standard error (`doubles` and `gammons` per 100 games; `passes`, its doubles that are passed, and `takes`, in %); `replies`: for each opening move and reply roll, which settings play what.
- `pr.json`: PRs measured with eXtreme Gammon and published by others, and the line that turns points into equivalent PR.
- `timing/*.json`: the complete timing measurements.
