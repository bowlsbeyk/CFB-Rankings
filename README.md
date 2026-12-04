# Does Starting Ranked Explain SEC Strength?

A study of week-to-week AP poll movement, testing whether SEC teams look tougher mainly because they start the season ranked. Pre-registered plan with logged deviations; the main findings come from follow-up tests added during the analysis.

- **Plan:** [`METHODOLOGY.md`](METHODOLOGY.md), committed before any data was pulled.
- **Changes to the plan:** [`DEVIATIONS.md`](DEVIATIONS.md), each dated, with what had been seen at the time. Most were committed before use; the entries that were not say so.
- **Short version:** [`SUMMARY.md`](SUMMARY.md), a short summary; most of its numbers are collected with their sources in [`results/post_numbers.json`](results/post_numbers.json).

## About this study

- Kyle Bowlsbey is a Miami (ACC) fan, and the claim tested here is one he believed going in.
- The code and report were written with Claude Code under his direction.
- Several analysis choices changed during the work after earlier results had been seen. Each is logged in `DEVIATIONS.md` and listed in the report (§6).
- An outside review of the first version found that the schedule result (H5) mixed a real effect with a measurement artifact. The findings below reflect the corrected analysis; the original numbers are kept in the report.

## Status

| Step | State |
| --- | --- |
| Methodology committed | Done |
| Raw data frozen with checksums (`data/MANIFEST.json`) | Done |
| Data checks and deviations logged | Done |
| Team-week feature table and leakage tests | Done |
| Models trained on 2014–2023 (no 2020), selection rule frozen | Done |
| Season replay checked on training seasons (`results/replay_training.json`) | Done |
| Revised model (per-voter points, season record) logged and re-checked on training seasons | Done |
| Holdout (2024–2025) scored once (`results/holdout.json`) | Done: primary model passes |
| Hypothesis tests (`results/hypothesis.json`, `results/bias_tests.json`) | Done |
| Season-only strength rating (`results/season_rating_validation.json`) | Done |
| H5 sensitivity after outside review (`results/h5_sensitivity.json`) | Done |
| Report (`REPORT.md`) | Done; revised after outside review |
| 2026 counterfactual (`results/counterfactual_2026*.json`) | Run; every model fails a plausibility check (`results/base_rates_poll8.json`) |
| 2026 data re-frozen through week 11 (AP poll 12), 2026-11-19 | Done |
| 2026 data re-frozen through week 13, end of regular season (AP poll 14), 2026-12-04 | Done; 2014–2025 results unchanged |
| T5: ranking-independent strength of record (`results/t5_sor.json`) | Done |
| T6: early polls against the season's outcome (`results/t6_early.json`) | Done |
| Independent audit of T5/T6, corrections logged | Done |

## Findings

The full write-up, with 29 figures covering every step from data to counterfactual, is in [`REPORT.md`](REPORT.md). Figures are in [`results/figures/`](results/figures/). In brief, on 2014–2025 AP polls. Registered tests are marked as such; the rest were added during the analysis.

1. **Preseason standing persists for everyone** (registered, as defined in deviation 9). About half of a team's preseason standing still shows up after week five at the same record, margin and strength. It persists no more for the SEC than for the ACC.
2. **Voters do not score SEC games more generously** (added). For the same result against the same quality of opponent, SEC and ACC teams move alike after wins and after losses.
3. **SEC opponents are ranked higher on game day than their season results justify** (added). On a matched top-25 scale, SEC schedules look about 6 places tougher (of ~130) by opponents' game-day rank than by their final results (95% CI +2.9 to +8.9). The ACC shows no such effect, and the SEC-minus-ACC gap (+3.5, 95% CI −0.8 to +8.0) is not statistically clear. The first version reported a 13.7-place gap and said ACC schedules were undersold; most of that was a measurement artifact.
4. **Net effect:** SEC teams rank about one place above their current-season results (95% CI +0.3 to +1.9; added), similar to the Big 12. The ACC is not distinguishable from zero, and neither is the SEC-minus-ACC difference (+0.76, 95% CI −0.43 to +1.93). Not robust: with the rating calibrated to results against all outsiders, the SEC figure is −0.2 and ACC teams sit 2.6 places above the rating (descriptive calibration check, `results/calibration_check.json`).
5. **The registered tests on their own point slightly the other way.** The linear conference test (H1) favors the SEC only in a model that fits worse than predicting no change, and against Elo (H2) the poll rates ACC teams above Elo and SEC teams in line with it. The season-only yardstick replaced Elo after those results were seen, because preseason Elo carries two-thirds of last season.
6. **SEC preseason rankings are not unjustified** (added last, T1). SEC preseason-ranked teams finish almost exactly where their preseason rank predicts (+0.09 places, 95% CI −1.63 to +1.89); ACC preseason picks hold up no better.
7. **The SEC's schedule boost is season-long and shows no preseason link** (added last, T2). Per game, SEC opponents look 0.6 to 1.2 places better on game day than their seasons end up, in every part of the season; the ACC's are about even. Measured per game, the SEC-minus-ACC difference is clear in every part of the season (the coarser schedule-rank version in point 3 is not). With the rating calibrated to results against all outsiders, that per-game difference is not clear in any part of the season, and the whole-schedule difference reverses under both calibrations (descriptive calibration check). The SEC's own boost keeps its sign.
8. **It is not an in-season voter loop either** (added last, T3). SEC teams that lose to ranked SEC rivals end up ranked about where their seasons finish (+0.44 places, 95% CI −0.67 to +1.43), no differently from ACC teams. The SEC plays four times as many of these games, but each is judged like anyone else's. Every qualifying game is in [`results/t3_loop_games.csv`](results/t3_loop_games.csv).
9. **The results rating does not overrate the SEC** (added last, T4). Against power-conference opponents from other conferences, SEC teams match its predictions (−0.2 points a game, 95% CI −3.1 to +2.6). Against all outsiders they beat them by 3.3 points a game (95% CI +1.7 to +5.0), as do the Big Ten (+3.5) and Big 12 (+4.2). So "SEC schedules are tougher by results" is not a quirk of the rating. Raw head-to-head, the SEC went 58–46 against the ACC over 2014–2025.
10. **The SEC/ACC preseason swap could not be answered reliably.** Every model is stickier than real voters and fails a plausibility check that the real 2026 poll passes.
11. **By results alone, the SEC has the most top-25 teams** (added last, T5). Strength of record uses only scores and schedules: no polls, preseason or names. The SEC averages 5.5 teams per poll in its top 25 (polls 6+), the Big Ten 4.7 and the ACC 3.2. The SEC's lead is clear over the ACC (+2.27, 95% CI +1.23 to +3.31) but not over the Big Ten (+0.74, CI −0.55 to +2.03; descriptive). The AP lists 0.68 more SEC teams per poll than strength of record does (95% CI +0.20 to +1.16). On average the other power conferences are over-listed too (+0.18 per conference, 95% CI +0.03 to +0.32; the Big Ten −0.11), and the SEC's lead over that average (+0.50, CI −0.08 to +1.08) is not clear. The SEC's surplus is larger than the ACC's (+0.57, 95% CI +0.16 to +0.97). Neither reading is robust: calibrated to results against all outsiders, the SEC surplus falls to +0.08 and its margins over the other power conferences (−0.04) and the ACC (−0.56) turn negative; calibrated to power-conference outsiders only, the margin over the ACC is −0.20. Against a margin-based top 25 the surplus is +0.07 (descriptive).
12. **Early polls list more SEC teams than finish top 25 on results; a breakdown finds no evidence that ranked SEC teams fall out faster than usual** (added last, T6; breakdown added after results were seen). In polls 1–5 the AP holds 1.65 more SEC teams per poll than the end-of-regular-season strength-of-record top 25 (95% CI +0.51 to +2.80; 10 of 11 seasons), the most of any conference. The other power conferences are over-listed early too (+0.47 per conference on average, 95% CI +0.13 to +0.81), and the SEC's lead over them (+1.19, CI −0.23 to +2.60) and over the ACC (+1.04, CI −0.48 to +2.55) is not clear, so the logged reading is "shared, not SEC-specific". The label is not robust under the literal rule (SEC minus ACC turns negative, −0.15, under one calibration), though the SEC's own surplus stays positive in all 14 checks. At the rates seen for every team at those AP ranks, SEC teams drop out of the final top 25 about as expected (+0.07 beyond expected, CI −0.65 to +0.78): mostly, the SEC has the most ranked teams. Measured in hindsight; not proof of intent.
13. **Same record so far, the SEC team is ranked higher during the season** (T8, logged and coded before it ran, 2026-11-05). Each SEC team in the strength-of-record top 30 is paired with a team from another power conference with the same losses and strength of record within 3 places. The AP ranks the SEC team 2.5 places higher (95% CI +1.2 to +3.8; 10 of 11 seasons; 605 pairs): reading SEC NAME PREMIUM SHOWN, robust to every pre-set check, including both calibrations (+1.9, +2.6); a sixth check, AP rank instead of rank points, is algebraically identical and not counted. Against ACC teams alone: +3.3 (11 of 11 seasons). The committee: +1.8. Post hoc checks: with scoring margin held fixed too, +2.0; regression-adjusted, +2.3; placebo with each conference in the SEC's place: Big Ten +0.0, Big 12 −1.0, Pac-12 +1.1 (not clear), ACC −2.7 (a penalty). The premium is +4.3 when the SEC team was ranked higher in the preseason and +0.4 when it was not, and shrinks from +3.7 (polls 6–8) to +1.5 (poll 12 on). The count-based tests (11, 12) missed it because the AP holds only modestly more SEC teams than results alone (+0.68 per poll, not robust) but *places* each higher than the same résumé from elsewhere. [`results/t8_matched.json`](results/t8_matched.json), [`results/t8_posthoc.json`](results/t8_posthoc.json).
14. **The committee, counted by top-25 spots, is not clearly SEC-heavy** (T7, 2026-11-05). Committee SEC spots minus strength-of-record SEC spots: +0.42 per ranking (95% CI −0.12 to +0.96), INCONCLUSIVE; slightly more SEC teams than the AP lists the same week (+0.18, CI +0.00 to +0.35). [`results/t7_committee.json`](results/t7_committee.json).

15. **Head start, by conference** (post hoc, descriptive, 2026-11-05; see 19: preseason calls were largely borne out). Splitting T8's pairs by preseason AP position: teams from every conference except the ACC (+1.1, not clear) keep a preseason head start over same-résumé teams; SEC teams start ahead in 55% of pairs (ACC 32%, Big 12 28%), gain +3.0 from a level start (the only clear gain) and nearly erase a deficit (−0.5), while ACC teams that start behind stay 6.1 places down. [`results/t8_start_check.json`](results/t8_start_check.json).
16. **Our ratings against ESPN and SP+** (T9, logged 2026-11-19 before the historical data were pulled; one probe had shown 2026 values). Agreement is high (rank correlation 0.98 with ESPN's strength of record, 0.95 with SP+), but ours rank SEC teams lower relative to other power conferences (+2.8 places vs ESPN, +5.7 vs SP+): reading OURS IS HARSHER ON THE SEC. External historical values are post-bowl. [`results/t9_external.json`](results/t9_external.json).
17. **EPA per play as a third yardstick** (T10, logged 2026-11-19). SEC teams in T8's pairs rank on average 4.4 places higher than their matches by opponent-adjusted EPA per play. With EPA held fixed too, the premium is +1.9 (95% CI +0.5 to +3.3; 8 of 11 seasons): INCONCLUSIVE under the pre-set rule. Matched on EPA instead: +2.9 (11 of 11). ACC penalty with EPA fixed: -2.1. [`results/t10_epa.json`](results/t10_epa.json).
18. **Season's end on ESPN's yardstick** (post hoc, 2026-11-19). Final AP poll after the bowls, matched on ESPN's final strength of record: SEC +0.2 (CI -1.7 to +2.1), no conference clear. Weak test (one poll a season). [`results/t8_espn_matched.json`](results/t8_espn_matched.json).

19. **What survives independent review** (post hoc, 2026-11-19). Three reviewers checked T7–T10: one rebuilt T8 with its own code and matched every number. Their points, reproduced in [`results/t8_verification.json`](results/t8_verification.json): part of the gap is voters anticipating real quality (the SEC teams finish 2.0 SOR places ahead of their matches, the ACC teams 3.6 behind); allowing for how the season ended, SEC +1.9 (CI +0.9 to +2.9), ACC -1.5; with the preseason gap held fixed, SEC +1.8, ACC -1.7; SEC against ACC +3.6, Big Ten +3.3, Big 12 +2.0 (not clear), Pac-12 -0.1; at the last regular-season poll, on our yardstick, +0.8 (not clear), so the season's-end null is about timing and sample size. The premium may partly be a brand-program effect. T8 was about the seventh design aimed at an SEC effect.

20. **Before and since NIL** (post hoc, descriptive, 2026-11-19; 2014–2019 vs 2021–2025, little power). On the field, by results only, the SEC did not decline: strength-of-record top-25 teams per poll 5.2 → 5.9 (the SEC grew from 14 to 16 teams in 2024), regular-season win share against power-conference outsiders 44% → 60% (30 and 25 games). In the polls, the SEC's extra credit grew: the same-record premium +1.8 → +3.4 places (+1.2 → +2.7 allowing for how the season ended), AP minus strength-of-record SEC teams per poll +0.36 → +1.06. None of the era differences is statistically clear. The frozen schedule data hold postseason games for 2023–2025 only (champions Michigan, Ohio State, Indiana), so playoff results are not part of any rating here. [`results/era_check.json`](results/era_check.json).
21. **2026 "ranked wins"** (descriptive, through the end of the regular season). SEC teams played 83 games against opponents ranked on game day (Big Ten 57, Big 12 51, ACC 37) and won 35, 32 of them against SEC rivals; 15 of those wins came against teams now outside the strength-of-record top 25 (Big Ten 4, Big 12 5, ACC 5 of 5). Examples: Texas A&M (AP #9 on game day, finished 90th by strength of record), Mississippi State (#16–24, finished 69th), Missouri (#13–25, finished 36th). [`results/ranked_wins_2026.csv`](results/ranked_wins_2026.csv).

22. **Postseason records by conference** (descriptive, 2026-11-19; pulled separately because the frozen schedule files hold only 2023–2025 postseasons; no rating uses these games). SEC: 41–28 (59%) in 2014–2019, 36–23 against other power conferences, playoff 9–4; 30–34 (47%) in 2021–2025, 24–25 against other power conferences, playoff 10–10. Big Ten: 30–27 → 39–23 (63%), playoff 2–3 → 13–8. ACC: 31–34 → 23–30. Champions: SEC in 2015, 2017, 2019, 2021 and 2022; Big Ten in 2014, 2023, 2024 and 2025; ACC (Clemson) in 2016 and 2018. Bowl games carry opt-outs and motivation effects, so read them as one more signal, not a clean test. [`results/postseason_by_conference.json`](results/postseason_by_conference.json).

## 2026 regular season: who is over- and underrated (exploratory)

After week 13, the end of the regular season (AP poll 14, before the conference championship games), comparing each team's AP rank with its rank by the season-only rating (this season's schedule-adjusted margins and wins and losses; "by results" below means this rating, not the strength of record used for Miami), and checking that voters have also moved it more (or less) than results usually earn. Not a hypothesis test.

- **Overrated:** Arizona (AP #14, 19th by results), Florida (#18, 24th).
- **Underrated:** Ohio State (#20, 13th), LSU (unranked at 7-5, 16th).
- Seven of the eight SEC teams in the AP top 25 have schedules that look tougher by opponents' AP rank than by opponents' 2026 results.
- **Miami** (11-1, AP #4) is #2 by strength of record (between #2 and #5 across all 11 settings), #5 by wins and losses and #4 by scoring margin. By opponents' 2026 results its schedule is 41st toughest of 138 ([`results/schedule_strength_2026.csv`](results/schedule_strength_2026.csv)); by opponents' game-day AP rank it is 72nd. Table: [`results/sor_2026.csv`](results/sor_2026.csv); chart: [`fig28`](results/figures/fig28_2026_sor.png).

Chart: [`results/figures/fig22_2026_over_under.png`](results/figures/fig22_2026_over_under.png). Full table: [`results/rankings_2026.csv`](results/rankings_2026.csv).

## Reproduce

```bash
pip install -r requirements.txt
export CFBD_API_KEY=...    # free key: https://collegefootballdata.com/key
python run_all.py          # downloads and verifies the raw data, then rebuilds everything
```

Raw data is not committed: CollegeFootballData.com's terms do not allow publishing stored raw API responses. `src/fetch_data.py` (the first step of `run_all.py`) downloads every raw file, schedules from the pinned cfbfastR-data commit and polls from the CFBD API, and fails unless each matches the checksum in `data/MANIFEST.json`. Once the files are present, the rest of the run is offline.

Data provided by [CollegeFootballData.com](https://collegefootballdata.com) and [sportsdataverse/cfbfastR-data](https://github.com/sportsdataverse/cfbfastR-data).

## Exploratory: team bias finder

`src/team_bias.py` compares each team's actual poll movement with the model's prediction, using out-of-season predictions on the training seasons only. It was not part of the registered plan.

```bash
python src/team_bias.py                 # leaderboard and conference summary (revised model)
python src/team_bias.py --team Miami    # one team, week by week
```

Results are written to `results/team_bias_*.csv` and `results/conference_bias_*.csv`.
