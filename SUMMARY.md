# Is the SEC overrated, or just good?

**One-page summary of this study.** Every number below comes from a result file in [`results/`](results/), and most are collected with their source keys in [`results/post_numbers.json`](results/post_numbers.json). Everything rebuilds with `python run_all.py`. The full write-up is [`REPORT.md`](REPORT.md).

## The question

Kyle Bowlsbey, a Miami fan, went in believing two things:

1. **"Miami has played nobody" is false.** Judged only on this season, Miami's record is strong.
2. **SEC schedules look hard because SEC teams start the season ranked.** So many SEC teams are ranked that they "swap seats": a loss is a good loss to a ranked team, a win is a tough win over one, and the cycle keeps going. Put Big Ten or ACC teams in their place and they would look just as strong.

## How it was tested

- **Seasons:** AP polls for 2014–2025, leaving out 2020 (11 seasons), plus a descriptive look at 2026 through the end of its regular season (week 13).
- **Yardsticks:** built only from that season's scores and schedules. They use no polls, no preseason information and no team names.
  - **Strength of record** ranks teams: how likely a typical top-25 team would be to post this record or better against this schedule. It grades résumés, not raw strength.
  - **A season-only rating** (schedule-adjusted scoring margins and wins and losses) is used for schedules, poll places and the "good loss" check.
- **Procedure:**
  - The original plan was committed before any data was pulled ([`METHODOLOGY.md`](METHODOLOGY.md)).
  - Later changes were logged with what had been seen at the time ([`DEVIATIONS.md`](DEVIATIONS.md)).
  - The last two tests (T5 and T6) got an independent audit of their code and wording.
  - Several rounds of fact-checking then checked this summary against the result files, with reviewers told to knock each claim down. The T7–T10 sections, added on 2026-11-05 and 2026-11-19, came after those rounds; they were checked separately (see the verification note in the README).
- **Caveat:** every result in this summary comes from tests added mid-study, after earlier results had been seen, and both yardsticks replaced the planned Elo yardstick. Most of these tests were logged before they ran. The exceptions are marked below:
  - the whole-schedule check (an outside reviewer ran it first);
  - the margin-based comparison (a design reviewer computed an approximate version first);
  - the descriptive comparisons and the calibration check added while writing this summary (logged afterwards, before publication).

## Strength of record vs strength of schedule

These two get mixed up constantly, and the difference drives everything in this study.

- **Strength of schedule** asks how good your opponents were. It says nothing about whether you beat them.
- **Strength of record** asks how hard it would be for a typical top-25 team to post your record against your exact schedule. It already includes the schedule: a tougher schedule makes the same record more impressive, a softer one less.
- **Why record wins:** teams barely control their schedule, but they control the results. Playing eight ranked teams and losing four is not a better résumé than playing two and winning both, unless the record against that schedule says so.
- **"Ranked" is not a measure of opponents.** Here opponents are judged by how they have actually played this season, not by their poll rank on game day.

2026 after week 13, the end of the regular season ([`results/sor_weekly.csv`](results/sor_weekly.csv), [`results/schedule_strength_2026.csv`](results/schedule_strength_2026.csv); ranks among 138 FBS teams, 1 = toughest schedule or best record):

  | Team | Record | Schedule rank (by opponents' results) | Strength-of-record rank |
  |---|---|---|---|
  | Texas | 10-2 | 1 | **4** |
  | Oklahoma | 8-4 | 4 | **21** |
  | Florida | 8-4 | 5 | **19** |
  | Ole Miss | 8-4 | 13 | **23** |
  | Alabama | 9-3 | 22 | **13** |
  | Georgia | 11-1 | 35 | **3** |
  | Miami | 11-1 | 41 | **2** |
  | Utah | 12-0 | 52 | **1** |

- **Tough schedule, middling record:** Oklahoma and Florida have the 4th- and 5th-toughest schedules but went 8–4 and rank only 21st and 19th on record.
- **Tough schedule, strong record:** Texas has the toughest schedule and went 10–2, so it ranks 4th.
- **Softer schedule, near-perfect record:** Utah went 12–0 against the 52nd schedule and ranks 1st; Miami went 11–1 against the 41st and ranks 2nd.

## Hypothesis 1: Miami "played nobody". **Not supported by results.**

After week 13 of 2026, the end of the regular season and before the conference championship games ([`results/sor_2026.csv`](results/sor_2026.csv), [`fig28`](results/figures/fig28_2026_sor.png)). The data were re-frozen on 2026-12-04; the week-8 and week-11 versions of this section are in git history.

- **Ranking:**
  - Miami is 11–1 (its loss: 31–24 at Notre Dame in week 10), AP #4 and **#2 by strength of record**, between #2 and #5 across all 11 settings.
  - Ahead of it by strength of record: Utah (12–0).
  - Miami is #5 by wins and losses and #4 by scoring margin.
- **Schedule by results:** counted by how its opponents have actually played in 2026, Miami's schedule is **41st toughest of 138**.
- **Schedule by game-day poll:** counted by opponents' AP rank on game day, it is 72nd. The game-day poll undersells Miami's schedule by 31 places.
- **Best win:** 33–20 at Wake Forest in week 3. Wake Forest was unranked then. It finished the regular season 11–1, AP #7 and #7 by strength of record, and its only loss is to Miami.

One season of games: this part is descriptive, not a test.

## Hypothesis 2: rankings make SEC schedules look hard. **Partly supported: during the season, SEC teams are ranked about two places above teams with the same record so far, and ACC teams about one and a half to two and a half below. Part of the gap is voters anticipating real quality.**

### The direct test: same record so far, different conference (T8, added 2026-11-05)

It was logged, and its code committed, before it ran ([`results/t8_matched.json`](results/t8_matched.json)).

- **Design.** In every AP poll from poll 6 on, each SEC team in the strength-of-record top 30 is paired with a team from another power conference that has **the same number of losses** and nearly the same strength of record (within 3 places). The test asks which of the two the AP voters rank higher.
- **Result: SEC NAME PREMIUM SHOWN.** The SEC team is ranked **2.5 places higher** (95% CI +1.2 to +3.8; higher in 10 of 11 seasons). The 605 pairs come from 92 SEC team-seasons, so the interval is computed across seasons, not pairs. Dropping any one season leaves +2.1 to +2.8, every interval above zero.
- **Not clear against every conference:** split by the match's conference, the SEC team is ranked clearly higher than same-record ACC (+3.6) and Big Ten (+3.3) teams, but not clearly higher than Big 12 (+2.0) or Pac-12 (−0.1) teams (see the review section below).
- **Robust to every real pre-set check:** a tighter or looser match (±2 or ±5 places), matching on wins and losses alone, and both calibrations of the rating to results against outsiders (+1.9 and +2.6). (A sixth logged check, AP rank in place of rank points, turned out to be algebraically the same as the main test and cannot fail, so it is not counted.)
- **Against ACC teams with the same résumé:** the SEC team is ranked **3.3 places higher** (CI +1.6 to +4.9; 11 of 11 seasons).
- **The playoff committee does it too:** +1.8 places (CI +0.8 to +2.7; 9 of 11 seasons).
- **On the playoff bubble** (SEC teams ranked 6th to 16th by strength of record): +2.7 places (CI +0.9 to +4.6).

**Checks that tried to knock it down** (added after the result was seen, logged before they ran; [`results/t8_posthoc.json`](results/t8_posthoc.json)):

- **Same scoring margin too.** Requiring the pair to be within 10 places on schedule-adjusted margin as well: still **+2.0** (CI +0.9 to +3.1). The premium is not SEC teams winning by more.
- **Regression adjustment** for the small remaining résumé and margin gaps in each pair: **+2.3** (CI +1.2 to +3.2).
- **Placebo, each conference in the SEC's place.** If the matching itself were biased, every conference would show a premium. It doesn't:

  | Conference | Places above its same-résumé matches | Reading |
  |---|---|---|
  | SEC | **+2.5** (CI +1.2 to +3.8) | premium |
  | Pac-12 (2014–2023) | +1.1 (CI −0.8 to +3.1) | not clear |
  | Big Ten | +0.0 (CI −0.8 to +0.9) | none |
  | Big 12 | −1.0 (CI −2.5 to +0.6) | not clear |
  | ACC | **−2.7** (CI −4.2 to −1.2) | penalty |

  The SEC is the only conference that gets a premium. The ACC is the only one that pays a penalty.
- **Where it comes from: the preseason poll.**
  - **SEC team ranked higher in the preseason than its match:** **+4.3 places** (CI +3.3 to +5.3; every one of the 11 seasons).
  - **SEC team not ranked higher in the preseason:** +0.4 (CI −0.6 to +1.4), no clear premium.
  - **By stage of the season:** the premium is +3.7 in polls 6–8, +2.5 in polls 9–11 and +1.5 from poll 12 on. It shrinks but is still clear in the last regular-season polls.

**Why the earlier tests missed it.** They counted *how many* SEC teams were in the top 25. T8 asks *where* they are placed against teams with the same record. The AP top 25 holds only modestly more SEC teams than results alone (+0.68 per poll, not robust), but during the season it puts each one about 2.5 places higher than a non-SEC team with the same résumé. That is the perception beyond our results-only ratings that Kyle described, and it starts with the preseason poll. T9 and T10 below show part of it may be earned.

**The committee, counted the earlier way (T7; [`results/t7_committee.json`](results/t7_committee.json)).** Counted by top-25 spots, the committee's SEC total is not clearly above strength of record (+0.42 per ranking, CI −0.12 to +0.96). It lists slightly more SEC teams than the AP that same week (+0.18, CI +0.00 to +0.35).

### The head start, conference by conference (post hoc, descriptive; [`results/t8_start_check.json`](results/t8_start_check.json))

Each same-résumé pair is split by which team was ranked higher in the **preseason** AP poll ([`chart`](results/figures/linkedin/06_head_start.png)):

  | Conference | How often it started ahead | Started ahead | Started level | Started behind |
  |---|---|---|---|---|
  | SEC | 55% | +4.3 (CI +3.3 to +5.3) | +3.0 (CI +0.9 to +5.2) | -0.5 (CI -1.6 to +0.6) |
  | Pac-12 | 47% | +3.5 (CI +1.7 to +5.3) | +0.1 (CI -3.3 to +3.6) | -1.9 (CI -3.3 to -0.5) |
  | Big Ten | 47% | +3.0 (CI +1.5 to +4.5) | -1.7 (CI -3.8 to +0.3) | -4.1 (CI -5.8 to -2.4) |
  | Big 12 | 28% | +2.4 (CI +1.1 to +3.8) | +0.5 (CI -2.1 to +3.0) | -3.7 (CI -5.4 to -2.1) |
  | ACC | 32% | +1.1 (CI -0.4 to +2.6) | -1.7 (CI -3.4 to +0.0) | -6.1 (CI -7.5 to -4.7) |

- **Preseason head starts stick (but see the review below: they were largely borne out).** In every conference except the ACC (+1.1, CI −0.4 to +2.6), teams that started ahead of their same-résumé match stay clearly ahead in-season; outside the SEC, teams that started behind stay clearly behind. Much of this split simply shows that preseason rank persists for everyone.
- **The SEC starts ahead most often** (55% of its pairs, against 32% for the ACC and 28% for the Big 12).
- **The SEC also does well from a level or a behind start** (+3.0 level, the only clear gain; −0.5 behind), but these are small groups (61 level SEC pairs, almost all both unranked in the preseason) with no test of the differences. The continuous adjustment below is the better guide: the SEC sits higher at the same head start rather than keeping it better. ACC teams that start behind stay about 6 places down.
- Added after the T8 result was seen; the split was refined once more after a first look. Both changes were logged before each run.

### Independent yardsticks (T9 and T10, logged 2026-11-19 before the historical data were pulled; one probe had shown 2026 values)

**Our ratings against ESPN and SP+ (T9; [`results/t9_external.json`](results/t9_external.json), [`chart`](results/figures/linkedin/08_vs_espn_spplus.png)).**
- **Overall agreement is high:** rank correlation 0.98 between our strength of record and ESPN's, 0.95 between our margin rating and SP+ (2014–2025).
- **But ours are tougher on the SEC.** Among each external top 40, our strength of record ranks SEC teams 2.8 places lower, relative to the other power conferences, than ESPN's does (CI +0.2 to +5.4). Our margin rating ranks them 5.7 places lower than SP+ (CI +3.3 to +8.1). Logged reading: **OURS IS HARSHER ON THE SEC.**
- **Timing caveat:** ESPN's and SP+'s historical values are final, after the bowls; ours end with the regular season.
- **What it means:** either our results-only ratings undervalue SEC teams, or ESPN's and SP+'s credit them with something results alone don't show. These data can't say which. We could not load ESPN's method pages to check how they rate opponents, so we make no claim about their internals.

**EPA per play as a third yardstick (T10; [`results/t10_epa.json`](results/t10_epa.json)).**
- **SEC teams rate better per snap than same-record matches.** In the T8 pairs, the SEC team is on average 4.4 places better than its match by opponent-adjusted EPA per play.
- **Holding EPA fixed too** (logged primary): the premium shrinks to **+1.9 (CI +0.5 to +3.3)**, positive in 8 of 11 seasons, one short of the pre-set 9. Logged reading: **INCONCLUSIVE**.
- **Matching on EPA instead of record:** +2.9 (CI +1.3 to +4.4), 11 of 11 seasons: premium shown.
- **The ACC penalty survives with EPA held fixed:** -2.1 (CI -3.6 to -0.7).
- **Counts:** by EPA, the SEC has slightly *more* top-25 teams than the AP lists (−0.45 per poll, CI −0.94 to +0.04, not clear; the other power conferences show the same, −0.53).

**At season's end, on ESPN's yardstick (post hoc; [`results/t8_espn_matched.json`](results/t8_espn_matched.json)).** In the final AP poll after the bowls, an SEC team is ranked +0.2 (CI -1.7 to +2.1) places above a team with the same losses and nearly the same ESPN strength of record. No conference shows a clear premium or penalty (ACC +1.9 (CI -0.6 to +4.4)). One poll a season makes this test weak (57 SEC pairs). On our own yardstick the last regular-season poll gives a similar +0.8 (see below), so this reflects timing and sample size, not ESPN.

**Putting it together** ([`chart`](results/figures/linkedin/07_premium_robustness.png)):
- During the season, the polls place SEC teams about two to two and a half places above teams from other power conferences with the same record so far, and ACC teams about one and a half to two and a half below. The SEC premium is clear under every check of our record- and margin-based ratings; with per-play efficiency (EPA) also matched it is +1.9 and inconclusive under the pre-set rule.
- Part of the SEC premium may be earned. SEC teams with the same record rate better per snap, go on to finish their seasons ahead of their matches, and are rated higher by ESPN and SP+ than by our ratings.
- The ACC penalty (a post hoc placebo) also shows with EPA held fixed (−2.1, CI −3.6 to −0.7); it was not run under the other checks.
- In the last polls of the season there are too few pairs to tell, on ESPN's yardstick or ours.

### What survives independent review (2026-11-19; post hoc, [`results/t8_verification.json`](results/t8_verification.json))

Three independent reviewers checked these results before publication. One rebuilt T8 from the raw files with its own code and matched every number. The other two fact-checked every claim and attacked the method. Their points, each reproduced in the repository:

- **Part of the gap is voters anticipating real quality.** The SEC teams in these pairs went on to finish the regular season 2.0 strength-of-record places ahead of their matches on average, and the ACC teams 3.6 places behind. Allowing for that, the current résumé gap and the margin gap:
  - **SEC:** +1.9 (CI +0.9 to +2.9; 10 of 11 seasons).
  - **ACC:** -1.5 (CI -2.9 to -0.1; 2 of 11 seasons).
  - **Big Ten:** -0.9 (CI -1.6 to -0.1; 3 of 11 seasons). Big Ten teams also tend to finish ahead of their matches, but get no extra credit for it.
  - This uses hindsight, so read it as a bound on how much could be forecasting, not as a test.
- **The preseason poll explains some, not most.** Holding the preseason AP gap fixed (unranked = 26):
  - **SEC:** +1.8 (CI +1.1 to +2.5; 10 of 11 seasons).
  - **ACC:** -1.7 (CI -2.9 to -0.4; 1 of 11 seasons).
  - Each preseason place a team led its match by is worth about a quarter to a third of a place in-season, for every conference (SEC 0.25, the smallest). So the SEC doesn't "keep its head start better"; it sits higher at the same head start.
  - Preseason calls were largely borne out on the field, so a head start is partly earned.
- **It differs by opponent.** Split by the match's conference:

  | SEC against | Places | Seasons positive |
  |---|---|---|
  | ACC | +3.6 (CI +2.2 to +5.1) | 11 of 11 |
  | Big Ten | +3.3 (CI +1.7 to +4.9) | 10 of 11 |
  | Big 12 | +2.0 (CI -0.9 to +5.0) | 8 of 11 |
  | Pac-12 | -0.1 (CI -1.8 to +1.6) | 4 of 9 |

- **Conference or brand?** In the reviewer's breakdown, the premium also follows big programs outside the SEC (Ohio State, Oregon) and skips some SEC teams (Kentucky, Missouri). These data can't separate the SEC name from brand programs, which the SEC has the most of.
- **Season's end.** In the last regular-season poll, on our own yardstick, the SEC premium is +0.8 (CI -0.9 to +2.4; 7 of 11 seasons), about the same as on ESPN's (+0.2). With so few pairs, neither can tell whether it is gone. That is a matter of timing and sample size, not of ESPN versus us.
- **Sample.** The 605 pairs come from 92 SEC team-seasons. Dropping any one season leaves +2.1 to +2.8.
- **Many tests.** T8 was about the seventh design aimed at an SEC-specific effect, and the first to find one. Each was logged before it ran, but which became the headline was chosen after seeing the others. Its p-value (0.003) survives a rough correction for about 20 test families only borderline.

### Before and since NIL, the postseason, and 2026's "ranked wins" (added 2026-11-19; descriptive)

**Why NIL is the dividing line.** Since July 2021 players can be paid for their name, image and likeness, and the transfer portal lets them change schools. That changed the relationship between schools and players, and how teams recruit and keep talent. If talent can move every year, a reputation built over the previous decade should count for less, so a poll premium that held or grew since 2021 is worth checking against what teams did on the field. (2020 is left out of every comparison: COVID-shortened, with uneven schedules.)

**Postseason records** ([`results/postseason_by_conference.json`](results/postseason_by_conference.json), [`chart`](results/figures/linkedin/09_postseason.png)). Bowl and playoff games against FBS opponents. They were pulled separately, because the frozen schedule files hold only the 2023–2025 postseasons. No rating in this study uses them.

  | | 2014–2019 | 2021–2025 (since NIL) |
  |---|---|---|
  | SEC, all | 41–28 (59%) | 30–34 (47%) |
  | SEC vs other power conferences | 36–23 (61%) | 24–25 (49%) |
  | SEC in the playoff | 9–4 (69%) | 10–10 (50%) |
  | Big Ten, all | 30–27 (53%) | 39–23 (63%) |
  | Big Ten in the playoff | 2–3 (40%) | 13–8 (62%) |
  | ACC, all | 31–34 (48%) | 23–30 (43%) |

- **Champions:** SEC in 2015, 2017, 2019, 2021 and 2022; Big Ten in 2014, 2023, 2024 and 2025; ACC (Clemson) in 2016 and 2018.
- **2025:** the SEC went 4–10 in the postseason.
- **Caveat:** bowls carry opt-outs and motivation effects, so read this as one more signal, not a clean test.

**Polls before and since NIL** ([`results/era_check.json`](results/era_check.json); 6 and 5 seasons, so none of these changes is statistically clear):
- **Same-record premium:** +1.8 → **+3.4** places (+1.2 → +2.7 allowing for how the season ended).
- **On the regular-season field, no decline:** 5.2 → 5.9 SEC teams per poll in the results top 25 (the SEC grew from 14 to 16 teams in 2024). Regular-season win share against power-conference outsiders went 44% → 60%, over only 30 and 25 games.
- **Why the regular season can hide it:** SEC teams mostly play each other, so their results largely cancel within the conference. The postseason is where they meet everyone else.

**2026 "ranked wins"** ([`results/ranked_wins_2026.csv`](results/ranked_wins_2026.csv), through the end of the regular season):
- **Volume:** SEC teams faced an opponent ranked on game day 83 times (79 of them SEC rivals, so some games count twice, once for each SEC team) (Big Ten 57, Big 12 51, ACC 37).
- **Wins:** they won 35 (32 against SEC rivals), and **15** of those wins came against teams now outside the strength-of-record top 25.
- **Examples:** Texas A&M was AP #9 on game day and finished 90th by strength of record; Mississippi State (#16–24) finished 69th; Missouri (#13–25) finished 36th.
- **Not SEC-only:** all 5 of the ACC's ranked wins also came against teams now outside the results top 25. The SEC just has far more of them.

### The earlier tests

**What holds up (supports Kyle):**

- **Game-day rankings flatter SEC schedules, all season.**
  - **Whole schedules** ([`results/h5_sensitivity.json`](results/h5_sensitivity.json)):
    - Ranked by opponents' AP rank on game day, SEC schedules look about **5.7 places tougher** (of ~130) than they do ranked by those opponents' final results (95% CI +2.9 to +8.9).
    - With the final poll in place of the game-day poll, the gap is +1.1 (CI −0.4 to +2.4).
    - An outside reviewer ran this check before it was logged.
  - **Game by game** ([`results/preseason_tests.json`](results/preseason_tests.json), test T2):
    - SEC opponents look **0.66** rank points better on game day than their seasons end up in weeks 1–4, **1.16** in weeks 5–8 and **0.64** from week 9 on.
    - Early minus late is +0.02 (CI −0.48 to +0.53). So it runs all season, as much late as early, and there is no sign it starts with the preseason poll. The pre-set reading of T2 is "no link shown".
  - **Calibrated:** the SEC's own boost keeps its sign when the rating is calibrated to each conference's results against outsiders ([`results/calibration_check.json`](results/calibration_check.json); descriptive, added before publication). Whole schedules: +1.6 (CI −0.8 to +4.3, not clear) or +7.7, depending on the calibration. Per game: positive in every part of the season under both.
  - **Not SEC-only:** the Pac-12 (2014–2023) gets about as big a whole-schedule boost (+5.4, CI +1.0 to +10.2). The Big 12 (+3.3) and ACC (+2.2) get smaller boosts that are not statistically clear. Big Ten schedules go the other way (−5.2, CI −7.5 to −2.6).
- **Early polls list more SEC teams than finish top 25 on results** ([`results/t6_early.json`](results/t6_early.json), [`fig27`](results/figures/fig27_excess_by_stage.png)).
  - **Size:** in AP polls 1–5, the AP top 25 holds **1.65 more SEC teams per poll** than the end-of-regular-season strength-of-record top 25 (95% CI +0.51 to +2.80; 10 of 11 seasons).
  - **Robustness:** it is the most of any conference, and it stays positive in all 14 robustness checks (at least +0.93; +1.2 against a margin-based top 25).
  - **Shared:** on average, the other power conferences are also listed early above their results: Pac-12 +0.98, ACC +0.62, Big 12 +0.28, Big Ten +0.08, an average of +0.47 per conference (CI +0.13 to +0.81). None of the four is clear on its own.
  - **Not clearly SEC-specific:** the SEC's lead over that average (+1.19, CI −0.23 to +2.60) and over the ACC (+1.04, CI −0.48 to +2.55) is not statistically clear. The pre-set reading is therefore "shared with the other power conferences, not SEC-specific". Under the literal robustness rule it is not robust, because the SEC-minus-ACC gap turns slightly negative (−0.15) under one calibration.
  - **Hindsight:** the yardstick is hindsight. Early polls reflect what voters knew then; this is not proof of intent.
- **The SEC has the most early-ranked teams that later fade.**
  - In polls 1–5 the SEC holds 7.2 top-25 spots per poll, and 2.8 of them miss the final top 25 by record.
  - That volume likely adds to the "ranked" opponents on SEC schedules early in the season. This link was not tested directly.
- **The power conferences' extra AP spots come mostly at the expense of Group of 5 teams.** From poll 6 on, the AP lists 3.3 Group of 5 and other teams per poll; strength of record has 4.8 (descriptive; [`fig26`](results/figures/fig26_sor_levels.png)).

**What does not hold up:**

- **The SEC's strength is not a ranking artifact.** With no rankings used at all, from poll 6 on, the SEC has the most teams in the strength-of-record top 25 ([`results/t5_sor.json`](results/t5_sor.json), [`fig26`](results/figures/fig26_sor_levels.png)).
  - **Per poll:** SEC 5.5, Big Ten 4.7, Big 12 3.4, ACC 3.2, Pac-12 3.2.
  - **Over the ACC:** the SEC's lead is clear (+2.27, CI +1.23 to +3.31; 10 of 11 seasons).
  - **Over the Big 12 and Pac-12:** also clear, at +2.06 (CI +1.25 to +2.88) and +1.87 (CI +0.69 to +3.04; 2014–2023).
  - **Over the Big Ten:** not clear (+0.74, CI −0.55 to +2.03). The SEC had more in only 6 of 11 seasons.
  - **Logging:** the ACC comparison was logged in advance as a descriptive figure, not a test; the other three were computed while writing this summary.
  - **2026 regular season:** 9 of the strength-of-record top 25 are SEC teams.
- **The results rating does not overrate the SEC** ([`results/t4_referee.json`](results/t4_referee.json)).
  - **Against power-conference opponents from other conferences:** SEC teams match its predictions (−0.2 points a game, CI −3.1 to +2.6; 86 games).
  - **Against all outside opponents:** SEC teams beat it by 3.3 points a game (CI +1.7 to +5.0). So do the Big Ten (+3.5) and Big 12 (+4.2), so if anything the rating undervalues those three conferences against outsiders. The ACC (+0.1) and Pac-12 (+0.8) show no such gap.
  - **Head to head:** the SEC went 58–46 against the ACC.
- **Against a margin-based top 25, the AP's SEC count is about right** (descriptive; a design reviewer computed an approximate version before it was logged).
  - From poll 6 on, the AP lists +0.07 more SEC teams per poll than a top 25 ordered by scoring margin (CI −0.32 to +0.45).
  - Strength of record grades résumés, and a ranking by strength holds more SEC teams by design: about 1.5 per poll more in the study's simulation.
- **Preseason-ranked SEC teams hold up about as well as is typical for their preseason rank.**
  - They finish 0.27 places better than typical (95% CI from 2.15 places better to 1.61 worse; a shortfall in 5 of 11 seasons), so the pre-set "hyped" reading is not met.
  - The interval cannot rule out a shortfall of up to about 1.6 places.
  - 39% of preseason-ranked SEC teams finish outside the final strength-of-record top 25, against 54% for the ACC and 32% for the Big Ten.
- **SEC-versus-ACC comparisons of schedules and poll places depend on how the rating is calibrated** ([`results/calibration_check.json`](results/calibration_check.json); descriptive, added before publication).
  - **Uncalibrated:** game by game, SEC opponents look more flattered than ACC opponents in every part of the season: +0.56 (CI +0.06 to +1.14), +1.00 (CI +0.46 to +1.59) and +0.59 (CI +0.22 to +0.95). For whole schedules the gap is +3.5 (CI −0.8 to +8.0), not clear. SEC teams sit about one poll place above the season-only rating (+1.1, CI +0.3 to +1.9), against +0.35 for ACC teams.
  - **Why it matters:** the rating undervalues SEC teams against all outsiders (+3.3 points a game, above) but not ACC teams (+0.1), and it overrates ACC teams against power-conference outsiders (−3.1, CI −5.4 to −1.0).
  - **Calibrated to those results:** the per-game SEC-minus-ACC gap is no longer clear in any part of the season under the all-games calibration. The whole-schedule gap reverses under both calibrations (−6.9 and −4.6, both clear). The SEC's poll-place gap is −0.2 under one calibration and +1.5 under the other, and ACC teams then sit 2.6 to 4.0 places above the rating.
  - **Reading:** the data cannot say whether SEC schedules are flattered more than ACC schedules. The answer turns on how much of the SEC's success against outsiders is real.
- **Ranked SEC teams fall out at about the usual rate** (a descriptive breakdown, added after the results were seen; [`fig29`](results/figures/fig29_early_decomposition.png)).
  - Of the SEC's 7.2 early spots, 2.7 would be expected to miss the final top 25 at the rates seen for every team at those AP ranks. 2.8 do: **+0.07 beyond expected** (CI −0.65 to +0.78).
  - There is no evidence that each ranked SEC team is more overrated. But the interval allows up to 0.8 extra fading SEC teams per poll, about half the early surplus. The best estimate is that the surplus is mainly volume.
- **No sign that SEC teams get extra credit for "good losses"** ([`results/t3_loop.json`](results/t3_loop.json)).
  - After losing to a ranked SEC rival, SEC teams sit 1.20 places above where their seasons finish in the next poll.
  - That is only +0.44 places beyond what is typical for teams from all conferences after the same kind of loss from the same pre-game rank (CI −0.67 to +1.43; 152 games).
  - ACC teams: +0.96 (38 games).
  - This tests whether SEC teams are treated more softly than others in that spot, not whether such a loop exists for everyone.
- **The early gap shrinks** (descriptive, added after the results were seen). Measured against the end-of-season record, the SEC's extra AP spots fall:
  - **Polls 1–5:** +1.65 per poll.
  - **Polls 6–8:** +1.12 (CI +0.14 to +2.11).
  - **Final regular-season poll:** +0.45 (CI −0.24 to +1.15), which is not statistically clear.
- **The season-long surplus is not robust.**
  - **Primary result:** from poll 6 on, the AP lists 0.68 more SEC teams per poll than strength of record to date (CI +0.20 to +1.16; 9 of 11 seasons), mostly in polls 6–8.
  - **Against other power conferences:** on average they are over-listed too (+0.18 per conference; the Big Ten −0.11). The SEC's lead over that average (+0.50, CI −0.08 to +1.08) is not clear.
  - **Against the ACC:** the SEC's lead is clear (+0.57, CI +0.16 to +0.97; 10 of 11 seasons).
  - **Pre-set labels:** "over-ranked, shared with the other power conferences, not SEC-specific" and "SEC excess higher than ACC".
  - **Calibration 1, all outside games:** the SEC surplus falls to +0.08, and its leads over the other power conferences (−0.04) and the ACC (−0.56) turn negative.
  - **Calibration 2, power-conference outsiders only:** the surplus is +0.76 and its lead over the other power conferences +0.63, but its lead over the ACC turns negative (−0.20).
  - **Verdict:** the pre-set rule marks both labels not robust.

![Results-only top-25 teams per poll against AP top-25 teams per poll, by conference](results/figures/fig26_sor_levels.png)

![Extra AP top-25 spots against the end-of-season record, by stage of the season](results/figures/fig27_excess_by_stage.png)

## Bottom line

- **Same record so far, the SEC team is ranked higher during the season.** About 2.5 places above a team from another power conference with the same losses and strength of record so far, largest against ACC (+3.6) and Big Ten (+3.3) teams, about none against Pac-12 teams. Part of that is voters anticipating real quality, since those SEC teams tend to finish their seasons ahead of their matches. Allowing for how the season ended, about **+1.9** remains; holding the preseason gap fixed, **+1.8**. ACC teams sit about 1.5 to 2.7 places below. The gap shrinks through the season, and in the last polls there are too few pairs to tell. ESPN's and SP+'s rankings rate SEC teams higher than ours, so some of the remaining gap may be our yardstick.
- **Miami's résumé is backed by its results.** At the end of the regular season it is #2 by strength of record and top 5 in every setting. "Played nobody" is false: by results its schedule is 41st toughest of 138, while game-day rankings put it 72nd.
- **Game-day "ranked" opponents oversell SEC schedules, all season long.**
  - **Whole schedules:** about 6 places less tough by opponents' final results than game-day ranks make them look. The sign holds under both calibrations of the rating (+1.6, not clear, or +7.7).
  - **Not SEC-only:** the Pac-12 gets about as much.
  - **Versus the ACC:** whether SEC schedules are flattered more than ACC schedules depends on calibrating the rating, so it is not shown.
  - **Recommendation:** judge schedules by results, not by game-day ranks.
- **Early polls hold the most extra SEC teams.**
  - **Size:** 1.65 per poll more than finish in the top 25 by record, the most of any conference.
  - **Shared:** the other power conferences show it too, and the SEC's lead over them is not statistically clear.
  - **Mechanism:** those SEC teams then fade at about the usual rate for their ranks. Mainly, there are more of them.
- **By results alone, the SEC has the most top-25 teams.** Clearly more than the ACC, Big 12 and Pac-12; not clearly more than the Big Ten. So the SEC *earns* most of its top-25 spots. What its record alone does not explain is *where* those teams sit during the season: about 2.5 places higher than the same résumé from another conference (+1.9, inconclusive, with per-play efficiency also matched).
  - **Counts are not robust:** the season-long surplus in top-25 spots over strength of record shrinks to +0.08 under one calibration, and its pre-set labels fail the robustness rule.

## What this does not show

- **Not proof of intent.** Early polls reflect what voters knew then. "Not justified by how the season turned out" is hindsight.
- **Voters or the rating?** For the schedule comparisons, these data cannot separate voters overrating SEC teams from the rating underrating them; calibrating the rating erases or reverses those contrasts. The same-résumé premium (T8) survives both calibrations, but not every doubt: ESPN's and SP+'s rankings rate SEC teams higher than ours, and with per-play efficiency held fixed the premium shrinks to +1.9 and is inconclusive under the pre-set reading rule (8 of 11 seasons positive, 9 required).
- **Preseason knowledge.** The premium sits with SEC teams that were ranked higher in the preseason. Voters may know something in August that results have not shown yet. But with the same record, it lasts into the last regular-season polls (+1.5 from poll 12 on, CI +0.3 to +2.8), and preseason-ranked SEC teams finish about where typical for their preseason rank. In the final poll after the bowls, matched on ESPN's résumé ranking, it is no longer detectable.
- **One family of yardsticks.** The two main strength-of-record tests (T5 and T6) were each checked 14 ways:
  - 9 settings;
  - two calibrations to results against outsiders;
  - a rank-weighted count;
  - a wins-and-losses ranking;
  - one more results-based top 25.

  The checks that fail are the calibrations, reported above.
- **Many tests.** Many tests were run over the study, so read single intervals with that in mind. The sturdiest findings hold in most seasons and survive the checks:
  - the early-poll surplus (10 of 11 seasons, positive in all 14 checks);
  - the SEC's results-only lead over the ACC (10 of 11 seasons).
- **2026 is descriptive.** One regular season of games, conference championships not included; no test.

## Check it yourself

- **Most numbers, with their sources:** [`results/post_numbers.json`](results/post_numbers.json)
- **Test definitions:** `DEVIATIONS.md`. The relevant entries are:
  - the hypothesis-test definitions and the season-only rating (poll places);
  - the schedule-inflation test and its H5 sensitivity check;
  - T2, T3, T4, T5 and T6;
  - the post-audit corrections, the descriptive additions and the calibration check of 2026-10-31;
  - T7 and T8, and the post hoc checks of T8, of 2026-11-05;
  - the 2026 re-freeze, T9, T10 and the post hoc ESPN check of 2026-11-19.
- **Strength of record for every FBS team:** [`results/sor_weekly.csv`](results/sor_weekly.csv) covers each week from week 5 on, 2014–2025 (no 2020), plus 2026 through week 13 (end of regular season).
- **Rebuild everything:**
  1. `pip install -r requirements.txt`
  2. Set a free `CFBD_API_KEY`.
  3. Run `python run_all.py`.

  The raw data downloads from public sources and is checked against the checksums in `data/MANIFEST.json`.

Data: [CollegeFootballData.com](https://collegefootballdata.com) and [sportsdataverse/cfbfastR-data](https://github.com/sportsdataverse/cfbfastR-data). Code and write-up by Claude Code under Kyle's direction.
