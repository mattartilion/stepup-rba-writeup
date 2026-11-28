# Red team

The model and the rules, attacked. Simulated attackers who imitate the victim to different degrees, the real takeovers in the dataset, a stolen session, and an attacker who trains the profile to accept them. One command regenerates the chart and every table on this page (about nine minutes; it also saves its scores under `data/` for the challenger build):

```powershell
.venv\Scripts\python.exe scripts\build_redteam.py
```

(or `make redteam`).

Every attack here is a simulated choice of feature values for one login row, scored offline against a public research dataset. Nothing on this page is a tool or a procedure for use against a real system.

## The attackers

All of them have the victim's password. They differ in what else they know. The first three and the very targeted attacker are the models of Wiefling et al. (ACM TOPS 2022, section 5); the generators are in `src/stepup/attackers.py`, separate from the model and the harness.

| Attacker | Knows | The simulated login |
|---|---|---|
| **Naive** | Nothing about the victim | An address from the pool of attack addresses, and a random or a popular user agent. Half and half, as in the paper. |
| **VPN (paper's pools)** | That users are in the service's main country | The paper's own simulation: an attack address in the main country, drawn at random from the failed attempts, and one of the ten most popular user agents among legitimate logins. Not given the victim. |
| **Targeted (paper's pools)** | The same, plus what is most common | The paper's own simulation: one of the ten busiest attack addresses in the main country, and one of the ten busiest user agents among failed attempts. Not given the victim. |
| **VPN (per victim)** | This victim's usual country | A random attack address in that country, and one of the ten most popular user agents among legitimate logins. |
| **Targeted (per victim)** | This victim's usual country, network and device | An attack address on the victim's own network if one is known, otherwise in the country; and the most used user agent string for the victim's browser, operating system and device type. |
| **Very targeted** | Whatever the real attackers knew | The labelled takeovers in the dataset: real, not simulated. 86 of them hit accounts with history. |
| **Session theft** (ours) | Everything, because the victim signs in for them | The victim's own login, feature for feature. |
| **Profile poisoning** (ours) | How the profile learns | The same attack login repeated, to see how long the scorers keep objecting. |

"Attack addresses" are, as in the paper, the addresses of failed login attempts that carry the dataset's attack-IP flag.

**Choices where the paper is silent or cruder, each kept simple:**

- **Two versions of the VPN and targeted attackers.** The paper simulates both from shared pools in the service's main country, without reference to the individual victim: that is the "paper's pools" version, built as closely as the paper's description allows. The "per victim" version is stricter and is this project's addition: each attack is built for its victim from that victim's own usual country, network and device, read from their history at that moment.
- **The main country** is the country most legitimate logins have come from so far (Norway throughout).
- **"From the failed login attempts"** is read as one draw per attempt, so an address that tried more often is drawn more often. For the paper's targeted attacker, the user agents are the busiest among all failed attempts.
- **"Most occurring" means the top ten**, recomputed once per day of data.
- **The attack-IP flag is left off the simulated logins.** They are drawn from flagged addresses, so letting a scorer use the flag would catch all of them by construction.
- **No exit in the country.** If no attack address is known in the victim's country, the VPN attacker falls back to a naive address. That happens in under 0.1% of per-victim attacks.

## How it is measured

- **Injection.** At about 5,000 randomly chosen honest logins in each history group, one attack of each kind is built for that user at that instant and scored against exactly the history the real login saw. The attack login is never remembered: a test shows that honest scores are bit-for-bit identical with and without the red team.
- **No look-ahead.** Attackers draw only on logins strictly earlier than the attack, the same guarantee the harness gives the scorers. A test changes the future and checks that earlier attacks do not change.
- **Thresholds from honest traffic only.** Each threshold is set so the scorer challenges a fixed share of honest logins with history. The attacks never move a threshold. A rule has no threshold, so it appears at its own challenge rate: 0.72% for "new country", 5.34% for "at least 3 of the 4".
- **Same attacks for every scorer.** The full Freeman model, its IP address ratio alone, and the two rules all judge the identical attack logins.

## Results

In the chart, the solid line is the full model, the broken line is its IP address ratio alone, the circle is the "new country" rule and the square is "at least 3 of the 4". A scorer is doing something only where it challenges attackers more often than it challenges honest users.

<!-- BEGIN GENERATED: do not edit by hand, rerun the build script -->

Computed from `data/logins.parquet` by `src/stepup/redteam.py`, in one pass with the honest traffic and the real takeovers: 20,055 attack moments, one simulated attack of each kind at each.

![Detection against challenge rate for each attacker: the model's curve and two rules as points](red-team-chart.svg)

### Headline: detection at the friction of "new country" (0.72% of honest logins challenged)

| Attacker | Attacks | "New country" rule | Freeman model | IP address ratio alone | Attack-IP flag |
|---|---|---|---|---|---|
| naive | 14,935 | 98.2% (98.0 to 98.4) | 36.3% (35.5 to 37.1) | 98.2% (98.0 to 98.4) | not applicable |
| VPN (paper's pools) | 14,935 | 25.1% (24.4 to 25.8) | 18.7% (18.1 to 19.3) | 25.0% (24.3 to 25.7) | not applicable |
| targeted (paper's pools) | 14,935 | 25.1% (24.4 to 25.8) | 16.2% (15.6 to 16.8) | 25.2% (24.5 to 25.9) | not applicable |
| VPN (per victim) | 14,935 | 0.1% (0.0 to 0.1) | 4.9% (4.5 to 5.2) | 0.1% (0.1 to 0.1) | not applicable |
| targeted (per victim) | 14,935 | 5.0% (4.7 to 5.4) | 0.0% (0.0 to 0.0) | 0.1% (0.0 to 0.1) | not applicable |
| very targeted (real takeovers) | 86 | 80.2% (70.6 to 87.3) | 25.6% (17.5 to 35.7) | 79.1% (69.3 to 86.3) | 54.7% (44.2 to 64.7) |
| session theft | 14,935 | 0.8% (0.7 to 1.0) | 1.0% (0.8 to 1.1) | 0.8% (0.7 to 1.0) | not applicable |

Victims with at least one earlier successful login. Each cell is the share of attack logins challenged, with a 95% interval. The attack-IP flag is not applicable to simulated attackers: their addresses are drawn from flagged addresses, so the flag would catch all of them by construction.

### The Freeman model at higher friction

| Attacker | Model at 5% | Model at 10% | Model at 25% (every 4th login) | Model at 50% (every 2nd login) | "at least 3 of the 4" rule (5.34%) |
|---|---|---|---|---|---|
| naive | 68.0% (67.3 to 68.8) | 81.4% (80.7 to 82.0) | 97.5% (97.2 to 97.7) | 99.7% (99.6 to 99.8) | 99.6% (99.5 to 99.7) |
| VPN (paper's pools) | 48.0% (47.2 to 48.8) | 65.4% (64.7 to 66.2) | 88.1% (87.6 to 88.6) | 98.6% (98.4 to 98.8) | 61.4% (60.6 to 62.2) |
| targeted (paper's pools) | 45.1% (44.3 to 45.9) | 65.0% (64.3 to 65.8) | 90.2% (89.7 to 90.6) | 98.8% (98.6 to 99.0) | 80.5% (79.9 to 81.1) |
| VPN (per victim) | 27.5% (26.7 to 28.2) | 47.2% (46.4 to 48.0) | 79.8% (79.1 to 80.4) | 95.3% (94.9 to 95.6) | 47.4% (46.6 to 48.2) |
| targeted (per victim) | 0.0% (0.0 to 0.0) | 0.0% (0.0 to 0.0) | 5.0% (4.7 to 5.4) | 50.0% (49.2 to 50.8) | 0.1% (0.0 to 0.1) |
| very targeted (real takeovers) | 43.0% (33.1 to 53.6) | 59.3% (48.7 to 69.1) | 77.9% (68.1 to 85.4) | 81.4% (71.9 to 88.2) | 81.4% (71.9 to 88.2) |
| session theft | 6.5% (6.1 to 6.9) | 12.4% (11.9 to 13.0) | 28.1% (27.4 to 28.8) | 52.7% (51.9 to 53.5) | 6.4% (6.0 to 6.8) |

Victims with history. 25% and 50% are the paper's friction of a re-authentication every 4th to 2nd login.

### Challenge rate actually achieved on honest logins with history

| Score | Target 0.72% | Target 5.00% | Target 10.00% | Target 25.00% | Target 50.00% |
|---|---|---|---|---|---|
| Full model | 0.72% | 5.00% | 10.00% | 25.00% | 50.00% |
| IP address ratio alone | 0.72% | 5.00% | 10.00% | 25.00% | 50.00% |

The IP address ratio takes few distinct values, so its threshold cannot always reach a target: it stops at the nearest achievable rate below it.

### By the victim's history length

| Attacker | Victim's earlier successful logins | Attacks | "New country" rule | Model at 0.72% | Model at 25.00% |
|---|---|---|---|---|---|
| naive | 0 | 5,120 | 100.0% (99.9 to 100.0) | 97.5% (97.1 to 97.9) | 100.0% (99.9 to 100.0) |
| naive | 1 | 4,860 | 97.6% (97.2 to 98.0) | 72.8% (71.5 to 74.0) | 99.7% (99.5 to 99.8) |
| naive | 2 to 5 | 5,096 | 98.2% (97.8 to 98.5) | 27.4% (26.2 to 28.6) | 99.2% (98.9 to 99.4) |
| naive | 6 or more | 4,979 | 98.8% (98.5 to 99.1) | 9.8% (9.0 to 10.6) | 93.6% (92.9 to 94.3) |
| VPN (paper's pools) | 0 | 5,120 | 100.0% (99.9 to 100.0) | 97.5% (97.1 to 97.9) | 100.0% (99.9 to 100.0) |
| VPN (paper's pools) | 1 | 4,860 | 38.6% (37.2 to 40.0) | 43.1% (41.8 to 44.5) | 98.3% (97.9 to 98.6) |
| VPN (paper's pools) | 2 to 5 | 5,096 | 23.3% (22.1 to 24.4) | 11.2% (10.3 to 12.1) | 93.2% (92.4 to 93.8) |
| VPN (paper's pools) | 6 or more | 4,979 | 13.8% (12.9 to 14.8) | 2.6% (2.2 to 3.0) | 73.0% (71.8 to 74.2) |
| targeted (paper's pools) | 0 | 5,120 | 100.0% (99.9 to 100.0) | 97.5% (97.1 to 97.9) | 100.0% (99.9 to 100.0) |
| targeted (paper's pools) | 1 | 4,860 | 38.6% (37.2 to 40.0) | 38.4% (37.1 to 39.8) | 98.7% (98.3 to 99.0) |
| targeted (paper's pools) | 2 to 5 | 5,096 | 23.3% (22.1 to 24.4) | 9.1% (8.3 to 9.9) | 94.8% (94.2 to 95.4) |
| targeted (paper's pools) | 6 or more | 4,979 | 13.8% (12.9 to 14.8) | 1.8% (1.5 to 2.3) | 77.1% (75.9 to 78.3) |
| VPN (per victim) | 0 | 5,120 | 100.0% (99.9 to 100.0) | 97.5% (97.1 to 97.9) | 100.0% (99.9 to 100.0) |
| VPN (per victim) | 1 | 4,860 | 0.1% (0.1 to 0.3) | 8.9% (8.1 to 9.7) | 92.7% (92.0 to 93.4) |
| VPN (per victim) | 2 to 5 | 5,096 | 0.0% (0.0 to 0.1) | 4.2% (3.7 to 4.8) | 85.0% (84.0 to 86.0) |
| VPN (per victim) | 6 or more | 4,979 | 0.0% (0.0 to 0.1) | 1.6% (1.3 to 2.0) | 61.7% (60.4 to 63.1) |
| targeted (per victim) | 0 | 5,120 | 100.0% (99.9 to 100.0) | 97.5% (97.1 to 97.9) | 100.0% (99.9 to 100.0) |
| targeted (per victim) | 1 | 4,860 | 5.0% (4.4 to 5.7) | 0.0% (0.0 to 0.1) | 9.0% (8.3 to 9.9) |
| targeted (per victim) | 2 to 5 | 5,096 | 4.8% (4.3 to 5.5) | 0.0% (0.0 to 0.1) | 5.7% (5.1 to 6.3) |
| targeted (per victim) | 6 or more | 4,979 | 5.1% (4.6 to 5.8) | 0.0% (0.0 to 0.1) | 0.4% (0.2 to 0.6) |
| very targeted (real takeovers) | 0 | 54 | 100.0% (93.4 to 100.0) | 94.4% (84.9 to 98.1) | 100.0% (93.4 to 100.0) |
| very targeted (real takeovers) | 1 | 27 | 92.6% (76.6 to 97.9) | 63.0% (44.2 to 78.5) | 88.9% (71.9 to 96.1) |
| very targeted (real takeovers) | 2 to 5 | 32 | 81.2% (64.7 to 91.1) | 6.2% (1.7 to 20.1) | 90.6% (75.8 to 96.8) |
| very targeted (real takeovers) | 6 or more | 27 | 66.7% (47.8 to 81.4) | 11.1% (3.9 to 28.1) | 51.9% (34.0 to 69.3) |
| session theft | 0 | 5,120 | 100.0% (99.9 to 100.0) | 97.5% (97.1 to 97.9) | 100.0% (99.9 to 100.0) |
| session theft | 1 | 4,860 | 1.5% (1.2 to 1.9) | 2.5% (2.1 to 3.0) | 40.2% (38.8 to 41.6) |
| session theft | 2 to 5 | 5,096 | 0.7% (0.5 to 1.0) | 0.4% (0.3 to 0.6) | 31.9% (30.6 to 33.2) |
| session theft | 6 or more | 4,979 | 0.3% (0.2 to 0.4) | 0.0% (0.0 to 0.1) | 12.4% (11.5 to 13.4) |

One threshold per column, set on honest logins with history, applied to every group. With no history every rule fires and the model gives its first-login score, so the first row of each attacker says nothing about the attacker.

### Profile poisoning: share of the attacker's logins still challenged

| Attacker | Scorer | Victims | Every login remembered: login 1 | Every login remembered: login 2 | Every login remembered: login 3 | Every login remembered: login 5 | Every login remembered: login 10 | Every login remembered: login 21 | Only unchallenged logins remembered: every login |
|---|---|---|---|---|---|---|---|---|---|
| naive | "new country" rule | 14,935 | 98.23% | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | 98.23% |
| naive | "at least 3 of the 4" rule | 14,935 | 99.60% | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | 99.60% |
| naive | Full model at 0.72% | 14,935 | 36.29% | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | 36.29% |
| naive | Full model at 25.00% | 14,935 | 97.50% | 0.13% | 0.01% | 0.00% | 0.00% | 0.00% | 97.50% |
| naive | IP address ratio alone at 0.72% | 14,935 | 98.21% | 0.08% | 0.03% | 0.01% | 0.01% | 0.00% | 98.21% |
| VPN (per victim) | "new country" rule | 14,935 | 0.07% | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | 0.07% |
| VPN (per victim) | "at least 3 of the 4" rule | 14,935 | 47.45% | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | 47.45% |
| VPN (per victim) | Full model at 0.72% | 14,935 | 4.86% | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | 4.86% |
| VPN (per victim) | Full model at 25.00% | 14,935 | 79.77% | 1.61% | 0.06% | 0.00% | 0.00% | 0.00% | 79.77% |
| VPN (per victim) | IP address ratio alone at 0.72% | 14,935 | 0.09% | 0.00% | 0.00% | 0.00% | 0.00% | 0.00% | 0.09% |

The attacker signs in again and again with the same features. Under the first policy every successful password login joins the profile. Under the second a login joins only if it was not challenged, and the attacker cannot pass the challenge, so a first login that is challenged stays challenged for ever. Victims with history.

### Friction needed to block a given share of attackers, beside the paper's Table 1

| Attacker | Attackers blocked | Paper: a re-authentication every this many logins (history of 12) | Here, in the paper's unit: the median user's re-authentications in their first 12 logins | Here, as a rate, all users: honest challenge rate needed | Here, as a rate, most-attacked tenth: honest challenge rate needed |
|---|---|---|---|---|---|
| naive | 99.9% | every 2 | every 1.2 | 71.36% (every 1.4) | 97.94% (every 1.02) |
| naive | 99.5% | every 4 | every 2.4 | 45.06% (every 2.22) | 65.10% (every 1.54) |
| naive | 99% | every 6 | every 4 | 34.11% (every 2.93) | 41.87% (every 2.39) |
| naive | 98% | every 12 | every 6 | 22.89% (every 4.37) | 32.39% (every 3.09) |
| naive | 95% | every 12 | every 12 | 14.05% (every 7.12) | 16.50% (every 6.06) |
| naive | 90% | never | every 12 | 9.76% (every 10.2) | 9.46% (every 10.6) |
| VPN (paper's pools) | 99.9% | every 1.71 | every 1.09 | 80.03% (every 1.25) | 78.35% (every 1.28) |
| VPN (paper's pools) | 99.5% | every 3 | every 1.2 | 66.17% (every 1.51) | 61.39% (every 1.63) |
| VPN (paper's pools) | 99% | every 4 | every 1.71 | 59.68% (every 1.68) | 60.61% (every 1.65) |
| VPN (paper's pools) | 98% | every 6 | every 2.4 | 51.37% (every 1.95) | 50.79% (every 1.97) |
| VPN (paper's pools) | 95% | every 6 | every 4 | 35.29% (every 2.83) | 41.05% (every 2.44) |
| VPN (paper's pools) | 90% | every 12 | every 6 | 24.88% (every 4.02) | 24.12% (every 4.15) |
| targeted (paper's pools) | 99.9% | every 1.5 | every 1.09 | 76.40% (every 1.31) | 86.00% (every 1.16) |
| targeted (paper's pools) | 99.5% | every 2.4 | every 1.33 | 65.27% (every 1.53) | 59.21% (every 1.69) |
| targeted (paper's pools) | 99% | every 4 | every 1.71 | 57.32% (every 1.74) | 56.76% (every 1.76) |
| targeted (paper's pools) | 98% | every 6 | every 2.4 | 46.75% (every 2.14) | 47.87% (every 2.09) |
| targeted (paper's pools) | 95% | every 6 | every 4 | 32.45% (every 3.08) | 33.34% (every 3) |
| targeted (paper's pools) | 90% | every 12 | every 6 | 21.93% (every 4.56) | 21.48% (every 4.66) |
| VPN (per victim) | 99.9% | every 1.71 | every 1.09 | 97.87% (every 1.02) | 98.82% (every 1.01) |
| VPN (per victim) | 99.5% | every 3 | every 1.09 | 88.21% (every 1.13) | 97.86% (every 1.02) |
| VPN (per victim) | 99% | every 4 | every 1.09 | 80.30% (every 1.25) | 96.22% (every 1.04) |
| VPN (per victim) | 98% | every 6 | every 1.2 | 71.30% (every 1.4) | 67.48% (every 1.48) |
| VPN (per victim) | 95% | every 6 | every 2 | 54.58% (every 1.83) | 53.31% (every 1.88) |
| VPN (per victim) | 90% | every 12 | every 3 | 37.95% (every 2.64) | 36.81% (every 2.72) |
| targeted (per victim) | 99.9% | every 1.5 | every 1.09 | 99.98% (every 1) | 99.98% (every 1) |
| targeted (per victim) | 99.5% | every 2.4 | every 1.09 | 98.96% (every 1.01) | 99.97% (every 1) |
| targeted (per victim) | 99% | every 4 | every 1.09 | 98.05% (every 1.02) | 99.94% (every 1) |
| targeted (per victim) | 98% | every 6 | every 1.09 | 96.50% (every 1.04) | 98.33% (every 1.02) |
| targeted (per victim) | 95% | every 6 | every 1.09 | 92.82% (every 1.08) | 91.10% (every 1.1) |
| targeted (per victim) | 90% | every 12 | every 1.09 | 87.09% (every 1.15) | 87.04% (every 1.15) |

Here: victims and honest users with 6 or more earlier successful logins, the closest group to the paper's history of 12. The paper computes attacker scores on a tenth of users that includes those with the most failed login attempts; the last column keeps accounts with at least 6 failed attempts so far, the most-attacked tenth of honest logins in this group (399,591 honest logins, 494 attacks per attacker). The paper reports a median over users at one history size; this is a rate over all logins in the group, so the two are comparable in shape, not digit for digit. The paper's-unit column is the like-for-like one: the threshold is set to block the stated share of that attacker (victims with history), and the friction is the median over the 189,546 users with at least 12 successful logins of the challenges among their first 12, the first of which cannot be scored.

### What the simulated attacks looked like (victims with history)

| Attacker | Attacks | In the victim's usual country | On the victim's usual network | Exact address already used by the victim | Exact user agent already used by the victim |
|---|---|---|---|---|---|
| naive | 14,935 | 1.69% | 0.22% | 0.00% | 2.83% |
| VPN (paper's pools) | 14,935 | 74.30% | 16.54% | 0.03% | 6.96% |
| targeted (paper's pools) | 14,935 | 74.30% | 0.15% | 0.09% | 4.85% |
| VPN (per victim) | 14,935 | 99.93% | 31.95% | 0.01% | 6.98% |
| targeted (per victim) | 14,935 | 94.90% | 89.06% | 0.04% | 58.19% |
| session theft | 14,935 | 98.57% | 78.06% | 56.83% | 51.02% |

### Attack moments

| Victim's earlier successful logins | Moments (one attack of each simulated kind at each) |
|---|---|
| 0 | 5,120 |
| 1 | 4,860 |
| 2 to 5 | 5,096 |
| 6 or more | 4,979 |
| All | 20,055 |

Chosen at random (seed 20261126) among honest successful logins, at a different rate per group so the groups are about equal. The real takeovers are the 140 scored in the main pass, 86 of them with history.

### Attackers and MITRE ATT&CK techniques

| Attacker | What the attacker knows or does | Techniques |
|---|---|---|
| naive | Has the password. Knows nothing about the victim. | T1110.004 Brute Force: Credential Stuffing; T1110.003 Brute Force: Password Spraying |
| VPN (paper's pools) | As the paper simulates it: an attack address in the service's main country, popular user agent. Not given the victim. | T1110.004 Brute Force: Credential Stuffing; T1090 Proxy (nearest fit for choosing an exit country) |
| targeted (paper's pools) | As the paper simulates it: the busiest attack addresses in the main country and the busiest user agents of failed attempts. Not given the v… | T1078 Valid Accounts |
| VPN (per victim) | Knows this victim's usual country and signs in from an address there. | T1110.004 Brute Force: Credential Stuffing; T1090 Proxy (nearest fit for choosing an exit country) |
| targeted (per victim) | Also knows this victim's network and device and imitates them. | T1078 Valid Accounts |
| very targeted (real takeovers) | The labelled takeovers in the dataset. Real, not simulated. | T1078 Valid Accounts |
| session theft | Relays the victim's own sign-in, so every feature is the victim's. | T1557 Adversary-in-the-Middle; T1539 Steal Web Session Cookie; T1550.004 Use Alternate Authentication Material: Web Session Cookie |
| profile poisoning | Signs in repeatedly so their own features become part of the profile. | T1078 Valid Accounts; MITRE ATLAS AML.T0020 Poison Training Data (nearest fit) |

Consistent with docs/threat-model.md, where each ID and name was checked against attack.mitre.org.

<!-- END GENERATED -->

## What this shows

1. **Against an attacker who knows nothing, the rule is enough and the model is worse.** "New country" challenges 98% of naive attacks for 0.72% friction. The full model catches 36% at that friction and needs to challenge a quarter of honest logins to match the rule.
2. **Against an in-country attacker, the model earns its place, at a price.** Against the per-victim VPN attacker the rule is blind by construction: 0.1%. The model catches 5% at the rule's friction, 47% at 10% and 80% at the paper's friction of a challenge every 4th login. Against the paper's own VPN and targeted attackers it does better, 88% and 90% at that friction, partly because a quarter of users are not in the main country, so for them the paper's attack is a new country. The stricter rule is competitive, though: "at least 3 of the 4" catches 47% to 81% of these attackers for 5.3% friction, where the model at 5% catches 28% to 48%.
3. **Against the per-victim targeted attacker, nothing here works.** An attacker on the victim's own network with the victim's kind of device is challenged *less* often than an honest user: 0.0% at 10% friction and 5% at 25%. The attack looks more typical than honest logins do, because honest users change address and browser version and this attacker presents the most common version of everything. Stopping 99% of them would mean challenging 98% of honest logins.
4. **Session theft cannot be detected by any of these scorers, and that is a property of the signal, not a weakness of the model.** The attack login is the victim's login, so it is challenged exactly as often as the victim would be: at any threshold, detection equals the friction paid. The fix is outside risk scoring: a phishing-resistant factor, and binding the session to the device, as the threat model says.
5. **Profile poisoning takes one login unless updates are gated.** If every successful password login joins the profile, the attacker's second login is waved through by every scorer: the rule's challenge rate falls from 98% to 0%, and the model's from 97.5% to 0.1% even at a 25% threshold. If a login joins the profile only when it was not challenged, a first login that was challenged stays challenged on every later attempt. Gating profile updates is cheap, and it is the difference between a control that holds and one that lasts a single login. It does nothing for the attacks that were never challenged in the first place.
6. **The real takeovers behave like naive attackers, not targeted ones.** They are caught by "new country" 80% of the time and look nothing like the targeted simulation. On this evidence the real attackers in this dataset did not imitate their victims' location.

**Against the paper.**

**Verdict: no. With the paper's own attackers, the model does not reach the paper's detection at the paper's friction.** The paper reports blocking 99% of VPN and targeted attackers with a re-authentication about every 4th login. Here, with attackers built from the paper's own description and users with six or more earlier logins:

| To block 99% of... | Paper | Here, in the paper's unit | Here, as a rate over logins |
|---|---|---|---|
| VPN attackers (paper's pools) | a re-authentication every 4th login | every 1.7 logins | 59.7% of honest logins |
| targeted attackers (paper's pools) | every 4th login | every 1.7 logins | 57.3% |
| naive attackers | every 6th login | every 4th login | 34.1% |

At the paper's friction of a challenge every 4th login, the model blocks 88.1% of the paper's VPN attackers and 90.2% of its targeted attackers (victims with history), not 99%. To block 90% the paper needs a re-authentication every 12th login; here it takes one every 6th.

"The paper's unit" is the paper's own measure, rebuilt: set the threshold to block the stated share of the attacker, replay honest logins, and take the median user's number of re-authentications among their first 12 logins.

So the results are the same order of magnitude and the same shape (naive easiest, more friction for more detection). In the paper's own unit the naive attacker comes within one step of the paper's table at every level, and the paper's VPN and targeted attackers cost about twice the friction the paper reports. Restricting to the most-attacked tenth of accounts, as the paper's stratification leans towards, does not change this (59.7% becomes 60.6% for VPN at 99%).

**What still differs, none of it tested here:**

- **The unit: tested, and it is not the cause.** The paper reports the median number of logins until re-authentication over users at a history of 12, and the first version of this page compared that with a rate over all logins. Measured in the paper's own unit the gap narrows for the naive attacker (every 4th login against the paper's every 6th) and does not close for the VPN and targeted attackers (every 1.7 against every 4th). One ambiguity remains inside the unit: here a user's first login is not scored, so at most 11 of the first 12 can be challenged.
- **The data.** The public file is synthesised: addresses were regenerated network by network, and the authors say it gives similar but not identical results.
- **Counting.** The reference code counts a full address or user agent over the whole dataset, including the future; this evaluation counts from the past only.
- **Reading of the paper.** The paper's description of the pools leaves room: how many "most occurring" values, whether draws are weighted, which failed attempts supply the user agents. The choices made here are listed above.

The model itself is not in question: it reproduces the authors' scores to rounding error. What is not reproduced is the paper's attack evaluation, and the honest summary is "same shape, about twice the friction for in-country attackers, cause not isolated". The counting difference is unlikely to explain it: on the equivalence fixture it moves a typical score by under 1%.

The per-victim attackers are harder still: 99% of per-victim VPN attackers costs four challenges in five logins, and per-victim targeted attackers nearly every login.

**What this means for someone deploying it.**

- Use the cheapest signal first. A "new country" rule at under 1% friction removes untargeted attackers, which is also what the real takeovers in this data look like.
- Add the model, or a stricter rule, only for what the rule cannot see, and budget for the friction: catching 80% to 90% of in-country attackers costs a challenge on a quarter of honest logins.
- Do not count on any of this against an attacker who knows the victim's network and device, or who has the session. Those need a phishing-resistant factor.
- Gate profile updates on the login having passed unchallenged or having passed step-up. Without that, every result above lasts one login.

**Cautions.** The simulated attackers encode the choices listed above; different choices give different numbers, and the generator is published so they can be changed. The addresses and user agents in this dataset were regenerated when it was synthesised, so "an attack address on the victim's network" is a statement about labels that share a network, not about real routing. The intervals for simulated attackers are tight because the samples are large, not because the simulation is certain.
