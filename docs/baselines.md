# Rule baselines

The bar the Freeman model has to beat: the rules a team would write first, measured on the full dataset. One command regenerates the chart and every table on this page (about two minutes):

```powershell
.venv\Scripts\python.exe scripts\build_baselines.py
```

(or `make baselines`).

## How it is measured

The evaluation harness in `src/stepup/harness.py` replays the logins in time order. Each rule sees one login and that user's history, and the harness guarantees the history holds only logins strictly earlier than the one being judged. The same harness will run the Freeman model in phase 3, so the two are compared on identical terms.

Three decisions are fixed in the harness:

- **History is built from successful logins only.** A failed attempt is not evidence of how the real user signs in.
- **Only successful logins are scored.** A takeover is a successful login, and a failed login gives no access to protect. That is 12.5 million scored logins, 140 of them labelled takeovers. The 141st labelled row is a failed login and is not scored.
- **The placeholder account is left out.** One user id holds 45% of the file and is not a person (see the [data card](data-card.md)).

A takeover that succeeds does enter the victim's history, because a real system would not know it was an attack.

**The rules.** Each fires when the login has a value this user has never signed in with before: a new country, a new network (ASN), a new IP address, or a new device. A device is the device type with the operating system and browser. It is measured two ways: by names only, so a browser update is the same device, and by names and versions, so an update is a new device. The combinations count how many of four things are new (country, network, IP address, and device by names only): any of the 4, at least 2, at least 3, all 4.

**The two numbers.** *Challenge rate* is the friction: the share of logins not labelled as takeovers on which the rule fires. *Detection* is the share of labelled takeovers on which it fires, with a 95% Wilson interval because the count is small.

**Two populations.** On a user's first successful login there is no history, so every "new value" rule fires. That is true of 3.3 million honest first logins and of 54 of the 140 takeovers. Counting those as detections would flatter every rule equally, so the headline figures are for logins *with history* (at least one earlier successful login: 86 takeovers), and the figures for *all* logins are shown beside them.

The attack-IP flag is a reference line, not a rule a team could write: it comes with the dataset and is not learned from history.

## Results

<!-- BEGIN GENERATED: do not edit by hand, rerun the build script -->

Computed from `data/logins.parquet` by `src/stepup/baselines.py`: 12,541,438 successful logins scored, each against that user's strictly earlier successful logins.

![Challenge rate against takeover detection for each rule](baselines-chart.svg)

### Headline: challenge rate and detection per rule

| Rule | Kind | Challenge rate, with history | Takeovers detected, with history | 95% interval | Challenge rate, all | Takeovers detected, all | 95% interval |
|---|---|---|---|---|---|---|---|
| new country | Single rule | 0.72% | 69 of 86 (80%) | 71% to 87% | 26.88% | 123 of 140 (88%) | 81% to 92% |
| new network (ASN) | Single rule | 10.28% | 74 of 86 (86%) | 77% to 92% | 33.92% | 128 of 140 (91%) | 86% to 95% |
| new IP address | Single rule | 41.54% | 83 of 86 (97%) | 90% to 99% | 56.94% | 137 of 140 (98%) | 94% to 99% |
| new device (names only) | Single rule | 20.14% | 37 of 86 (43%) | 33% to 54% | 41.19% | 91 of 140 (65%) | 57% to 72% |
| new device (names and versions) | Single rule | 42.06% | 67 of 86 (78%) | 68% to 85% | 57.33% | 121 of 140 (86%) | 80% to 91% |
| any of the 4 | Combination | 48.44% | 83 of 86 (97%) | 90% to 99% | 62.02% | 137 of 140 (98%) | 94% to 99% |
| at least 2 of the 4 | Combination | 18.57% | 75 of 86 (87%) | 79% to 93% | 40.03% | 129 of 140 (92%) | 86% to 96% |
| at least 3 of the 4 | Combination | 5.34% | 70 of 86 (81%) | 72% to 88% | 30.28% | 124 of 140 (89%) | 82% to 93% |
| all 4 | Combination | 0.33% | 35 of 86 (41%) | 31% to 51% | 26.59% | 89 of 140 (64%) | 55% to 71% |
| new country and new device | Combination | 0.34% | 35 of 86 (41%) | 31% to 51% | 26.60% | 89 of 140 (64%) | 55% to 71% |
| new network and new device | Combination | 4.98% | 37 of 86 (43%) | 33% to 54% | 30.01% | 91 of 140 (65%) | 57% to 72% |
| attack-IP flag | Reference (given, not learned) | 4.82% | 47 of 86 (55%) | 44% to 65% | 6.41% | 76 of 140 (54%) | 46% to 62% |

### Scored logins by history length

| Earlier successful logins | Scored logins | Not labelled as takeover | Labelled takeovers |
|---|---|---|---|
| 0 | 3,304,501 | 3,304,447 | 54 |
| 1 | 1,899,114 | 1,899,087 | 27 |
| 2 to 5 | 3,416,266 | 3,416,234 | 32 |
| 6 or more | 3,921,557 | 3,921,530 | 27 |
| All | 12,541,438 | 12,541,298 | 140 |

### By history length (earlier successful logins)

| Rule | Challenge rate, 0 earlier | Detected, 0 earlier | Challenge rate, 1 earlier | Detected, 1 earlier | Challenge rate, 2 to 5 earlier | Detected, 2 to 5 earlier | Challenge rate, 6 or more earlier | Detected, 6 or more earlier |
|---|---|---|---|---|---|---|---|---|
| new country | 100.00% | 54 of 54 (100%) | 1.47% | 25 of 27 (93%) | 0.76% | 26 of 32 (81%) | 0.32% | 18 of 27 (67%) |
| new network (ASN) | 100.00% | 54 of 54 (100%) | 20.31% | 25 of 27 (93%) | 11.93% | 31 of 32 (97%) | 3.98% | 18 of 27 (67%) |
| new IP address | 100.00% | 54 of 54 (100%) | 50.06% | 26 of 27 (96%) | 46.32% | 32 of 32 (100%) | 33.24% | 25 of 27 (93%) |
| new device (names only) | 100.00% | 54 of 54 (100%) | 33.82% | 17 of 27 (63%) | 24.13% | 15 of 32 (47%) | 10.05% | 5 of 27 (19%) |
| new device (names and versions) | 100.00% | 54 of 54 (100%) | 48.50% | 23 of 27 (85%) | 47.97% | 28 of 32 (88%) | 33.79% | 16 of 27 (59%) |
| any of the 4 | 100.00% | 54 of 54 (100%) | 59.62% | 26 of 27 (96%) | 54.67% | 32 of 32 (100%) | 37.59% | 25 of 27 (93%) |
| at least 2 of the 4 | 100.00% | 54 of 54 (100%) | 32.40% | 25 of 27 (93%) | 22.32% | 31 of 32 (97%) | 8.60% | 19 of 27 (70%) |
| at least 3 of the 4 | 100.00% | 54 of 54 (100%) | 12.77% | 25 of 27 (93%) | 5.82% | 28 of 32 (88%) | 1.33% | 17 of 27 (63%) |
| all 4 | 100.00% | 54 of 54 (100%) | 0.87% | 17 of 27 (63%) | 0.33% | 13 of 32 (41%) | 0.07% | 5 of 27 (19%) |
| new country and new device | 100.00% | 54 of 54 (100%) | 0.89% | 17 of 27 (63%) | 0.34% | 13 of 32 (41%) | 0.07% | 5 of 27 (19%) |
| new network and new device | 100.00% | 54 of 54 (100%) | 12.19% | 17 of 27 (63%) | 5.41% | 15 of 32 (47%) | 1.10% | 5 of 27 (19%) |
| attack-IP flag | 10.88% | 29 of 54 (54%) | 8.04% | 19 of 27 (70%) | 5.24% | 16 of 32 (50%) | 2.89% | 12 of 27 (44%) |

<!-- END GENERATED -->

## What the rules get right, and where they fail

1. **"New country" is a strong baseline.** On logins with history it challenges 0.72% of honest logins and catches 80% of takeovers (interval 71% to 87%). The paper reports the Freeman model detecting 78% of the very targeted attackers, so the model has to beat this rule on friction or on the harder attackers, not on this headline.
2. **More sensitive rules buy little and cost a lot.** "New IP address" catches 97% but challenges 42% of honest logins, because honest users change address constantly. "At least 3 of the 4" is the better trade: 81% detection for 5.3% friction.
3. **Device rules are weak here.** By names only, a new device catches 43% of takeovers; counting versions raises that to 78% but challenges 42% of honest logins. Requiring a new device on top of a new country halves detection (80% to 41%), so many of these attackers present a device the victim already uses.
4. **Rules get worse exactly where the account matters most.** For users with six or more earlier logins, "new country" detection falls to 67% and the names-only device rule to 19%. A long history covers more countries and devices, which gives an attacker more ways to look familiar.
5. **A third of the takeovers are beyond any history-based rule.** 54 of 140 hit accounts with no earlier successful login. No rule or model that compares against the user's past can separate them; only global signals can. The attack-IP flag catches 54% of them, about the same as it does overall.
6. **Read these numbers with two cautions.** The intervals are wide: with 86 takeovers, one more or fewer moves detection by over a percentage point. And "honest" means "not labelled as a takeover", in data whose countries and addresses were regenerated, so the very low rate of honest country changes may partly reflect how the data was synthesised. These rules have also not yet met an attacker who knows them; a VPN in the victim's country defeats "new country" outright, and that is what phase 4 measures.
