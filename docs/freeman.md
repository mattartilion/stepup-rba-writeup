# Freeman model

The Freeman et al. risk score, written from scratch, checked against the authors' own code, and measured in the same harness as the [rule baselines](baselines.md). One command regenerates the chart and every table on this page (about five minutes):

```powershell
.venv\Scripts\python.exe scripts\build_freeman.py
```

(or `make freeman`).

**The short version.** The implementation reproduces the authors' scores to rounding error. On the labelled takeovers it does **not** beat the simplest rule: at the 0.72% friction of "new country", the rule catches 69 of 86 takeovers and the full model catches 22.

## The model

For each feature the model asks how much more common the login's value is in the world than in this user's own history, and multiplies the answers together:

```
score = (product over features of  p(value) / p(value | user))  x  p(user | attack) / p(user | legit)
```

- **Two features, each a hierarchy.** An IP address belongs to a network (ASN), which belongs to a country. A user agent string implies a browser, an operating system and a device type. Each level contributes with a weight, so a new address on a familiar network is less strange than a new country. The weights are the authors': 0.6, 0.3 and 0.1 for the IP hierarchy; 0.539, 0.268, 0.188 and 0.005 for the user agent.
- **p(value | user)** is the weighted share of the user's earlier logins that had this value at each level.
- **p(value)** is the same over everyone's earlier logins, with the exact value smoothed so that a value nobody has used still gets a small likelihood, not zero.
- **Never seen by this user at any level:** the feature multiplies the score by exactly 4. This is the authors' edge case; smoothing both sides would let two tiny numbers cancel.
- **The user term** is (1 / number of users) divided by the user's share of all logins. Every user is taken to be equally likely to be attacked, so a login to a rarely used account scores higher than the same login to a busy one.

The code is `src/stepup/freeman.py`, one small function per term, computed in logarithms so that nothing underflows. The scorer also returns the score taken apart: the IP address contribution, the user agent contribution and the user term, which add up to the total.

**Sources.** The formula is equation 1 of Wiefling et al. (ACM TOPS 2022, section 3). Every detail the paper leaves open is settled by the authors' reference notebook, [das-group/rba-algorithm](https://github.com/das-group/rba-algorithm) at commit `28fec46` (MIT licence). Nothing here is copied from it.

**Where the plan's summary differed from the sources.** The plan described a per-feature attack probability and a back-off that falls through to a coarser level only when a value is unseen. The reference has neither. The attack-probability term is the paper's optional equation 2; the paper says most of its studies do not use it, and the notebook does not implement it. And the levels are not a fall-back chain: every level always contributes, as a weighted sum.

## Equivalence with the reference: shown

Two independent checks, both in `tests/test_freeman.py`:

1. **The authors' published numbers.** The notebook prints 24 risk scores as its own expected result, for 50 logins in the real dataset. This implementation reproduces all 24 to a relative tolerance of one part in a billion. The test needs the dataset, so it is skipped where `data/` is absent.
2. **A saved fixture.** The authors' code was run here (after reading it; under pandas 3.1.1, where it also reproduces its own 24 numbers exactly) on 900 invented logins built to hit every path: familiar values, values new to the user at each level, values new to everyone, and an address seen under two networks. Its 600 scores are saved in `tests/fixtures/freeman_reference.json` with the commit hash, and this implementation matches every one.

**One deliberate difference.** To judge how established an exact IP address or user agent is, the notebook counts its occurrences across the whole login set it was given, including logins *later* than the one being scored. That is a look-ahead: it uses the future. The harness forbids it, so the reported results count from the past only (earlier logins plus the one being scored). The equivalence tests supply the notebook's whole-set counts to both sides, which is how the formula itself is shown to be identical. The table below gives the size of the effect on the fixture: under one percent for a typical score.

Two smaller differences: the notebook drops rows with any empty field (the 1,526 logins with no device type) and does not score a user's first login. Here those rows are kept, and a first login gets the formula's value for a login where every feature is unseen.

## How it is measured

Same harness, same population and same guarantees as the rules: only successful logins are scored and remembered, the placeholder account is excluded, and nothing sees the future. The global counts are running counts: at each login they hold every successful login strictly earlier, by anyone. The notebook does the same (it builds its global table from successful logins only, and updates it after each one), and the paper describes updating the hash tables after each successful login. Failed logins therefore count towards nothing. The notebook does not single out the placeholder account, whose 4 successful logins it would include; excluding them from 12.5 million cannot change any figure here, so only one version is shown.

A model has a threshold, not a yes or no: a login is challenged when its score is at or above the threshold. To compare with a rule, the threshold is set so the model challenges exactly the same share of honest logins as the rule does.

## Results

In the chart, the solid line is the full model and the broken lines are its two feature ratios on their own. Rules are named on the left panel only; the same markers appear on the right. Both axes of each panel are shares of that panel's population.

<!-- BEGIN GENERATED: do not edit by hand, rerun the build script -->

Computed from `data/logins.parquet` by `src/stepup/freeman_eval.py`: 12,541,438 successful logins scored, each against strictly earlier successful logins, in the same pass as the rule baselines.

![The Freeman model's curve of challenge rate against takeover detection, with the rules as points](freeman-chart.svg)

### Headline: the model at each rule's own challenge rate (logins with history)

| Rule | Rule's challenge rate | Rule detects | 95% interval | Model's challenge rate | Model detects | 95% interval |
|---|---|---|---|---|---|---|
| new country | 0.72% | 69 of 86 (80%) | 71% to 87% | 0.72% | 22 of 86 (26%) | 18% to 36% |
| at least 3 of the 4 | 5.34% | 70 of 86 (81%) | 72% to 88% | 5.34% | 37 of 86 (43%) | 33% to 54% |
| new network (ASN) | 10.28% | 74 of 86 (86%) | 77% to 92% | 10.28% | 51 of 86 (59%) | 49% to 69% |
| at least 2 of the 4 | 18.57% | 75 of 86 (87%) | 79% to 93% | 18.57% | 62 of 86 (72%) | 62% to 80% |
| new IP address | 41.54% | 83 of 86 (97%) | 90% to 99% | 41.54% | 70 of 86 (81%) | 72% to 88% |

### Detection at fixed challenge rates

| Target challenge rate | Achieved, with history | Detected, with history | 95% interval | Achieved, all | Detected, all | 95% interval |
|---|---|---|---|---|---|---|
| 0.50% | 0.50% | 19 of 86 (22%) | 15% to 32% | 0.50% | 4 of 140 (3%) | 1% to 7% |
| 0.72% (the "new country" rate) | 0.72% | 22 of 86 (26%) | 18% to 36% | 0.72% | 4 of 140 (3%) | 1% to 7% |
| 1.00% | 1.00% | 26 of 86 (30%) | 22% to 41% | 1.00% | 4 of 140 (3%) | 1% to 7% |
| 5.00% | 5.00% | 37 of 86 (43%) | 33% to 54% | 5.00% | 6 of 140 (4%) | 2% to 9% |
| 10.00% | 10.00% | 51 of 86 (59%) | 49% to 69% | 10.00% | 21 of 140 (15%) | 10% to 22% |

### By history length, at the threshold that matches "new country" (0.72%)

| Earlier successful logins | Honest logins | Model's challenge rate | Model detects | Rule's challenge rate | Rule detects |
|---|---|---|---|---|---|
| 0 | 3,304,447 | 97.51% | 51 of 54 (94%) | 100.00% | 54 of 54 (100%) |
| 1 | 1,899,087 | 2.64% | 17 of 27 (63%) | 1.47% | 25 of 27 (93%) |
| 2 to 5 | 3,416,234 | 0.42% | 2 of 32 (6%) | 0.76% | 26 of 32 (81%) |
| 6 or more | 3,921,530 | 0.06% | 3 of 27 (11%) | 0.32% | 18 of 27 (67%) |

### By history length, at the threshold that matches "at least 3 of the 4" (5.34%)

| Earlier successful logins | Honest logins | Model's challenge rate | Model detects | Rule's challenge rate | Rule detects |
|---|---|---|---|---|---|
| 0 | 3,304,447 | 100.00% | 54 of 54 (100%) | 100.00% | 54 of 54 (100%) |
| 1 | 1,899,087 | 15.99% | 18 of 27 (67%) | 12.77% | 25 of 27 (93%) |
| 2 to 5 | 3,416,234 | 4.74% | 14 of 32 (44%) | 5.82% | 28 of 32 (88%) |
| 6 or more | 3,921,530 | 0.71% | 5 of 27 (19%) | 1.33% | 17 of 27 (63%) |

### Ablation: detection at a target challenge rate, with the achieved rate (logins with history)

| Score | Target 0.72% | Target 1.00% | Target 5.00% | Target 10.00% |
|---|---|---|---|---|
| Full model | 22 of 86 (26%) at 0.72% | 26 of 86 (30%) at 1.00% | 37 of 86 (43%) at 5.00% | 51 of 86 (59%) at 10.00% |
| IP address ratio alone | 68 of 86 (79%) at 0.72% | 68 of 86 (79%) at 1.00% | 68 of 86 (79%) at 5.00% | 70 of 86 (81%) at 10.00% |
| User agent ratio alone | 2 of 86 (2%) at 0.72% | 2 of 86 (2%) at 1.00% | 9 of 86 (10%) at 5.00% | 9 of 86 (10%) at 5.96% |
| User term alone | 0 of 86 (0%) at 0.72% | 0 of 86 (0%) at 1.00% | 1 of 86 (1%) at 5.00% | 11 of 86 (13%) at 10.00% |
| Without the IP address | 1 of 86 (1%) at 0.72% | 3 of 86 (3%) at 1.00% | 14 of 86 (16%) at 5.00% | 26 of 86 (30%) at 10.00% |
| Without the user agent | 28 of 86 (33%) at 0.72% | 31 of 86 (36%) at 1.00% | 54 of 86 (63%) at 5.00% | 64 of 86 (74%) at 10.00% |
| Without the user term | 9 of 86 (10%) at 0.62% | 34 of 86 (40%) at 1.00% | 41 of 86 (48%) at 5.00% | 46 of 86 (53%) at 10.00% |

A part of the score that takes few distinct values cannot hit a target exactly: the achieved rate is the closest it gets without going over.

### What each part of the score says (logins with history)

| Part | Median multiplier, honest | Median multiplier, takeovers | Never seen at any level, honest | Never seen at any level, takeovers | Lowers the score, honest | Lowers the score, takeovers |
|---|---|---|---|---|---|---|
| IP address ratio | 0.227 | 4 | 0.69% | 79.07% | 95.32% | 20.93% |
| User agent ratio | 0.146 | 0.815 | 8.23% | 30.23% | 78.81% | 51.16% |
| User term | 0.692 | 1.08 | does not apply | does not apply | 61.98% | 46.51% |

Each part multiplies the score. A multiplier below 1 lowers it. "Never seen at any level" is the case where the part is fixed at 4.

### Friction needed to reach the paper's detection rates

| Detection the paper reports | Paper: median logins until re-authentication (history of 12) | Here, with history: detected | challenge rate needed | Here, 6 or more earlier logins: detected | challenge rate needed |
|---|---|---|---|---|---|
| 78.16% | 6 | 68 of 86 (79%) | 26.36% | 22 of 27 (81%) | 70.57% |
| 82.76% | 1.71 | 72 of 86 (84%) | 55.17% | 23 of 27 (85%) | 76.00% |
| 89.66% | 1 | 78 of 86 (91%) | 77.91% | 25 of 27 (93%) | 96.38% |
| 94.25% | 1 | 82 of 86 (95%) | 95.44% | 26 of 27 (96%) | 97.51% |

### Scoring speed

| Measure | Value |
|---|---|
| Logins scored | 12,541,438 |
| Mean time per score | 6.8 microseconds |

Measured during the full replay with a nanosecond clock read before and after every call that scores one login and returns its reasons, on one core, in pure Python. It includes the hash-table lookups for both histories and excludes reading the data and updating the histories.

### Equivalence with the reference notebook, on the saved fixture

| Measure | Value |
|---|---|
| Reference commit | 28fec46 |
| Logins scored by both | 600 |
| Largest relative difference, same inputs as the reference | 1.4e-15 |
| Median relative difference, counting from the past only | 0.7% |
| Largest relative difference, counting from the past only | 3.9% |

<!-- END GENERATED -->

## What this shows

1. **The model does not beat "new country" on the labelled takeovers.** At the same 0.72% friction the rule catches 69 of 86 and the model 22. The intervals (71% to 87% against 18% to 36%) do not overlap, so this is not noise. The model needs to challenge about a quarter of honest logins to reach the rule's detection.
2. **The IP address part alone is as good as the rule; the rest drags it down.** Ranking logins by the IP address ratio alone catches 68 of 86 at 0.72%. That is the rule in other clothes: its top score is "never seen at any level", which means a new country. Adding the user agent and the user term cuts detection to 22.
3. **Why the user agent hurts.** The IP address part separates the two groups sharply: it is at its maximum ("never seen at any level") for 79% of takeovers and 0.7% of honest logins. The user agent part does not: it is at its maximum for 30% of takeovers but also for 8% of honest logins, twelve times as many honest logins as the IP part flags, and for half of the takeovers it *lowers* the score, because the attacker's user agent looks familiar. Multiplying a sharp signal by a blurry one of the same size blurs the result.
4. **Why the user term hurts.** It raises the score of every login to an account with little history, whatever the login looks like. With one threshold for everyone, the challenges go to new accounts (2.6% of logins challenged for users with one earlier login) and almost never to established ones (0.06%). Established accounts are where the rule keeps working and the model stops: 3 of 27 takeovers caught against the rule's 18 of 27 for users with six or more earlier logins.
5. **This agrees with the paper more than it first appears.** The paper's own table for real takeovers ("very targeted") says that detecting 78% costs a re-authentication about every 6th login, and 83% about every 2nd. Here 79% costs a challenge on 26% of logins and 84% on 55%. The shape is the same: the model catches real takeovers only at high friction. The paper's headline of over 99% detection at low friction is for its simulated naive, VPN and targeted attackers, which phase 4 will build.
6. **First logins.** On all scored logins the model looks far worse (4 of 140 at 0.72%), because 26% of honest logins are first logins, they all get nearly the same high score, and they use up the whole challenge budget. That reflects a choice made here, since the reference does not score first logins at all. The comparison that means something is the one on logins with history.
7. **Speed.** About 7 microseconds per score in pure Python on one core. The paper reports 0.003 ms for one hash-table lookup and around 0.2 s per risk score for its own implementation, so the plan's "microseconds per login" target is met, and by a wide margin over the reference.

**Cautions.** There are 86 takeovers with history, and their features were regenerated when the data was synthesised; the labels do not match the paper's count (141 rows against 87). The weights were tuned by the authors, on the original data, against simulated attackers, not against these takeovers. None of this says the model is bad at what it was built for. It says that on the only real attacks in this file, a one-line rule is the stronger detector, and any claim for the model has to rest on attackers the rule cannot see, such as one using a VPN in the victim's country.
