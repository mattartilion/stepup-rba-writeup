# Efficacy

The first of the three assessments NIST SP 800-63B-4 asks of a risk signal: does it work? This page answers in the unit an operator lives with, alerts per million logins, not accuracy. One command regenerates the chart and tables on this page and on the other two assessment pages (about ten minutes):

```powershell
.venv\Scripts\python.exe scripts\build_assessments.py
```

(or `make assessments`).

## Why not accuracy

Attacks are rare. In this dataset there are 9.3 labelled takeovers per million logins by users with history. A scorer that challenges nobody is 99.999% accurate and catches nothing. What matters is how many logins are challenged, how many of those are real attacks, and how many attacks get through.

For a policy that challenges a share *f* of honest logins and a share *d* of attack logins, a million logins with *a* attacks among them produce:

- alerts: (1,000,000 - *a*) x *f* + *a* x *d*
- real attacks among them: *a* x *d*
- attacks missed: *a* x (1 - *d*)

An alert here is a challenged login: a user asked for a second factor. *f* and *d* are measured on the full dataset (honest logins and victims with history) and are the same figures as on the [red-team page](red-team.md). The attack rate *a* is the only assumption, so three are shown: the rate this dataset shows, and two hypothetical higher ones.

## Results

<!-- BEGIN GENERATED: do not edit by hand, rerun the build script -->

Computed from `data/logins.parquet` by `src/stepup/assessments.py`: 12,541,438 successful logins scored, and the same simulated attacks as the red-team page.

![Alerts per real attack caught against how common attacks are](efficacy-chart.svg)

### Per million logins, if the attacker is: very targeted (real takeovers)

| Policy | Honest logins challenged | Attacks challenged | At 9.3 attacks per million (as observed): alerts | attacks missed | alerts per attack caught | At 100 attacks per million (hypothetical): alerts | attacks missed | alerts per attack caught | At 1,000 attacks per million (hypothetical): alerts | attacks missed | alerts per attack caught |
|---|---|---|---|---|---|---|---|---|---|---|---|
| "new country" rule | 0.72% | 80.2% (70.6 to 87.3) | 7,204 | 1.8 | 964 | 7,276 | 19.8 | 91 | 7,992 | 197.7 | 10 |
| "at least 3 of the 4" rule | 5.34% | 81.4% (71.9 to 88.2) | 53,428 | 1.7 | 7,050 | 53,497 | 18.6 | 657 | 54,182 | 186.0 | 67 |
| Freeman model at 0.72% | 0.72% | 25.6% (17.5 to 35.7) | 7,199 | 6.9 | 3,023 | 7,222 | 74.4 | 282 | 7,445 | 744.2 | 29 |
| Freeman model at 5.00% | 5.00% | 43.0% (33.1 to 53.6) | 50,003 | 5.3 | 12,483 | 50,038 | 57.0 | 1,163 | 50,380 | 569.8 | 117 |
| Freeman model at 25.00% | 25.00% | 77.9% (68.1 to 85.4) | 250,005 | 2.1 | 34,467 | 250,053 | 22.1 | 3,210 | 250,529 | 220.9 | 322 |

An alert is a challenged login. Almost all alerts are honest users; "alerts per attack caught" says how many.

### Per million logins, if the attacker is: naive

| Policy | Honest logins challenged | Attacks challenged | At 9.3 attacks per million (as observed): alerts | attacks missed | alerts per attack caught | At 100 attacks per million (hypothetical): alerts | attacks missed | alerts per attack caught | At 1,000 attacks per million (hypothetical): alerts | attacks missed | alerts per attack caught |
|---|---|---|---|---|---|---|---|---|---|---|---|
| "new country" rule | 0.72% | 98.2% (98.0 to 98.4) | 7,206 | 0.2 | 788 | 7,294 | 1.8 | 74 | 8,172 | 17.7 | 8 |
| "at least 3 of the 4" rule | 5.34% | 99.6% (99.5 to 99.7) | 53,430 | 0.0 | 5,762 | 53,516 | 0.4 | 537 | 54,364 | 4.0 | 55 |
| Freeman model at 0.72% | 0.72% | 36.3% (35.5 to 37.1) | 7,200 | 5.9 | 2,131 | 7,232 | 63.7 | 199 | 7,553 | 637.1 | 21 |
| Freeman model at 5.00% | 5.00% | 68.0% (67.3 to 68.8) | 50,006 | 3.0 | 7,895 | 50,063 | 32.0 | 736 | 50,630 | 319.7 | 74 |
| Freeman model at 25.00% | 25.00% | 97.5% (97.2 to 97.7) | 250,007 | 0.2 | 27,540 | 250,072 | 2.5 | 2,565 | 250,725 | 25.0 | 257 |

An alert is a challenged login. Almost all alerts are honest users; "alerts per attack caught" says how many.

### Per million logins, if the attacker is: VPN (per victim)

| Policy | Honest logins challenged | Attacks challenged | At 9.3 attacks per million (as observed): alerts | attacks missed | alerts per attack caught | At 100 attacks per million (hypothetical): alerts | attacks missed | alerts per attack caught | At 1,000 attacks per million (hypothetical): alerts | attacks missed | alerts per attack caught |
|---|---|---|---|---|---|---|---|---|---|---|---|
| "new country" rule | 0.72% | 0.1% (0.0 to 0.1) | 7,197 | 9.3 | 1,049,493 | 7,196 | 99.9 | 97,704 | 7,190 | 999.3 | 9,763 |
| "at least 3 of the 4" rule | 5.34% | 47.4% (46.6 to 48.2) | 53,425 | 4.9 | 12,094 | 53,463 | 52.6 | 1,127 | 53,842 | 525.5 | 113 |
| Freeman model at 0.72% | 0.72% | 4.9% (4.5 to 5.2) | 7,197 | 8.9 | 15,902 | 7,201 | 95.1 | 1,481 | 7,238 | 951.4 | 149 |
| Freeman model at 5.00% | 5.00% | 27.5% (26.7 to 28.2) | 50,002 | 6.8 | 19,558 | 50,022 | 72.5 | 1,822 | 50,225 | 725.4 | 183 |
| Freeman model at 25.00% | 25.00% | 79.8% (79.1 to 80.4) | 250,005 | 1.9 | 33,661 | 250,055 | 20.2 | 3,135 | 250,548 | 202.3 | 314 |

An alert is a challenged login. Almost all alerts are honest users; "alerts per attack caught" says how many.

<!-- END GENERATED -->

## What this shows

1. **At the attack rate this dataset shows, almost every alert is an honest user.** The best policy here, the "new country" rule, raises about 7,200 alerts per million logins to catch 7.5 of the 9.3 real takeovers: 964 honest users challenged for each attack caught. That is a good trade for a step-up prompt and a poor one for anything that needs a person to look.
2. **The model at the paper's friction costs about 36 times as much per catch and catches no more.** At a challenge on a quarter of logins it raises 250,000 alerts per million and catches 7.2 of 9.3 real takeovers: 34,467 alerts per catch.
3. **Friction, not detection, sets the cost.** "New country" and "at least 3 of the 4" catch the same share of real takeovers (80% and 81%); the second raises seven times the alerts. Extra sensitivity is paid for on every honest login and collected only on the rare attack.
4. **The picture changes with the attacker, not just the rate.** Against an attacker who signs in from the victim's country, "new country" needs over a million alerts per catch: it is blind. There "at least 3 of the 4" is the cheapest policy that works at all (12,094 alerts per catch), and the model at 5% is next (19,558).
5. **Higher attack rates flatter every policy.** At 1,000 attacks per million the "new country" rule needs 10 alerts per catch. A result quoted without its attack rate says very little.

**Cautions.** The detection figures for real takeovers rest on 86 labelled cases, so their intervals are wide (shown in the tables). The observed attack rate counts only takeovers the service's incident response team identified; the true rate is at least that. Simulated attackers are the red team's, with the choices listed on that page.
