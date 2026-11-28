# Friction

The second assessment: what does the control cost honest users, and which ones? An average challenge rate hides who pays. This page splits it. One command regenerates the chart and tables on this page and on the other two assessment pages (about ten minutes):

```powershell
.venv\Scripts\python.exe scripts\build_assessments.py
```

(or `make assessments`).

Five policies are compared: the two rules, and the Freeman model at three thresholds. The model at 0.72% is set to challenge exactly as many honest logins as the "new country" rule, so those two columns show the same total friction falling on different people.

## Results

<!-- BEGIN GENERATED: do not edit by hand, rerun the build script -->

Computed from `data/logins.parquet` by `src/stepup/assessments.py`: 12,541,438 successful logins scored, and the same simulated attacks as the red-team page.

![Share of honest logins challenged by how long the user has been known](friction-chart.svg)

### Who is challenged: by how long the user has been known

| Earlier successful logins | Honest logins | "new country" rule | "at least 3 of the 4" rule | Freeman model at 0.72% | Freeman model at 5.00% | Freeman model at 25.00% |
|---|---|---|---|---|---|---|
| 0 | 3,304,447 | 100.00% | 100.00% | 97.51% | 100.00% | 100.00% |
| 1 | 1,899,087 | 1.47% | 12.77% | 2.64% | 15.25% | 39.72% |
| 2 to 5 | 3,416,234 | 0.76% | 5.82% | 0.42% | 4.30% | 31.41% |
| 6 or more | 3,921,530 | 0.32% | 1.33% | 0.06% | 0.64% | 12.29% |
| All with history | 9,236,851 | 0.72% | 5.34% | 0.72% | 5.00% | 25.00% |

A first login has nothing to compare with, so the rules always fire on it and the model gives it a high score.

### Who is challenged: by device type (logins with history)

| Device type | Honest logins | "new country" rule | "at least 3 of the 4" rule | Freeman model at 0.72% | Freeman model at 5.00% | Freeman model at 25.00% |
|---|---|---|---|---|---|---|
| mobile | 5,200,710 | 0.62% | 5.66% | 0.90% | 5.88% | 26.58% |
| desktop | 3,643,522 | 0.86% | 4.80% | 0.50% | 3.75% | 21.85% |
| tablet | 382,993 | 0.73% | 6.18% | 0.47% | 5.05% | 33.23% |
| bot | 57 | 3.51% | 3.51% | 1.75% | 3.51% | 5.26% |
| unknown | 9,539 | 0.32% | 5.18% | 0.22% | 3.01% | 34.27% |
| not recognised | 30 | 0.00% | 10.00% | 0.00% | 3.33% | 53.33% |

### Who is challenged: honest users on shared or flagged addresses (logins with history)

| The login's address | Honest logins | "new country" rule | "at least 3 of the 4" rule | Freeman model at 0.72% | Freeman model at 5.00% | Freeman model at 25.00% |
|---|---|---|---|---|---|---|
| Address on the attack list | 444,936 | 0.97% | 3.20% | 0.22% | 1.20% | 8.44% |
| Address not on the attack list | 8,791,915 | 0.71% | 5.45% | 0.75% | 5.19% | 25.84% |

The dataset does not say who uses a VPN. An honest login from an address on the attack list is the nearest thing it has: an address that attackers also used, which is typical of VPN exits, proxies and shared networks. Read it as a stand-in, not a measurement of VPN users.

### How the challenges are spread across users with at least 10 logins with history

| Policy | Users never challenged | Median user: share of logins challenged | Unluckiest tenth: at least this share challenged | Users challenged on half their logins or more | Share of all challenges borne by the most-challenged tenth of users |
|---|---|---|---|---|---|
| "new country" rule | 91.68% | 0.00% | 0.00% | 0.00% | 100.00% |
| "at least 3 of the 4" rule | 61.94% | 0.00% | 10.00% | 0.00% | 40.90% |
| Freeman model at 0.72% | 96.25% | 0.00% | 0.00% | 0.00% | 100.00% |
| Freeman model at 5.00% | 73.75% | 0.00% | 9.09% | 0.00% | 49.43% |
| Freeman model at 25.00% | 20.26% | 16.67% | 45.45% | 8.33% | 26.08% |

220,026 users have at least 10 honest logins with history.

<!-- END GENERATED -->

## What this shows

1. **New users pay most, under every policy.** A first login is always challenged by the rules and almost always by the model, because there is nothing to compare it with. That is 3.3 million logins, 26% of all successful logins, and it is the largest friction cost in the system. It is also unavoidable for any method that learns from history; the realistic choice is to treat the first login as enrolment and say so.
2. **The model concentrates friction on users with little history; the rule spreads it more evenly.** At the same overall rate, the model challenges 2.6% of logins by users with one earlier login and 0.06% by users with six or more, a 40-fold gap. The rule's gap is under 5-fold (1.5% against 0.3%). This comes from the model's user term, which raises the score of any login to a little-used account.
3. **Mobile users are challenged more by the model, desktop users more by the rule.** At 0.72% the model challenges 0.90% of mobile logins and 0.50% of desktop ones; the rule does the reverse (0.62% and 0.86%). Mobile users change network constantly, which the model's address and user agent parts react to and a country rule does not.
4. **Honest users on flagged addresses are not singled out.** Logins from addresses on the attack list are challenged slightly more by the rule (0.97% against 0.71%) and much less by the model (0.22% against 0.75%). Neither scorer uses the flag. This is the nearest the data gets to "VPN users", and it is a stand-in: the dataset does not record who uses a VPN.
5. **Most established users never see a challenge, until the threshold is loosened.** Among users with at least ten logins, 92% are never challenged by "new country" and 96% never by the model at the same rate; the friction falls on a small minority. At the paper's friction of a challenge every 4th login, only 20% escape, the median user is challenged on one login in six, and one user in twelve is challenged on at least half of their logins.

**What a deployer should take from it.** Report friction by group, not as one number. A policy that looks cheap on average can be expensive for new users or mobile users, and those are the users least likely to have a second factor set up.

**Cautions.** "Honest" means "not labelled as a takeover". Device type comes from the dataset's own parsing of the user agent. Addresses and user agents were regenerated when the data was synthesised, so the mobile and flagged-address splits describe this file and may not carry over to a real service.
