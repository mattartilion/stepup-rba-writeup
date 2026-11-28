# Privacy

The third assessment: what does the control cost in personal data, and how much protection is lost if it keeps less? A login profile is a record of where a person has been online. This page measures what happens to detection when the profile keeps less of the IP address. One command regenerates the chart and tables on this page and on the other two assessment pages (about ten minutes):

```powershell
.venv\Scripts\python.exe scripts\build_assessments.py
```

(or `make assessments`).

## The four levels

| Level | What the profile keeps about the address | Hierarchy the model uses |
|---|---|---|
| Full IP address | The exact address, its network and its country | address, network, country (weights 0.6, 0.3, 0.1) |
| IP address without its last number | A block of up to 256 neighbouring addresses, the network and the country | block, network, country (same weights) |
| Network only | The network (ASN) and the country | network, country (0.75, 0.25) |
| Country only | The country | country (1.0) |

The user agent part of the model is the same at every level. Where a level is dropped, the remaining weights keep their proportions and are scaled to sum to 1. At each level the threshold is reset so that the model challenges the same share of honest logins: the comparison is detection at equal friction. The attacks are the red team's, identical at every level.

## Results

<!-- BEGIN GENERATED: do not edit by hand, rerun the build script -->

Computed from `data/logins.parquet` by `src/stepup/assessments.py`: 12,541,438 successful logins scored, and the same simulated attacks as the red-team page.

![Detection as the profile keeps less of the IP address](privacy-chart.svg)

### Detection as the profile keeps less of the address: model at 0.72% friction

| What the profile keeps of the address | Honest logins challenged | naive | VPN (paper's pools) | VPN (per victim) | targeted (per victim) | very targeted (real takeovers) |
|---|---|---|---|---|---|---|
| Full IP address | 0.72% | 36.3% (35.5 to 37.1) | 18.7% (18.1 to 19.3) | 4.9% (4.5 to 5.2) | 0.0% (0.0 to 0.0) | 25.6% (17.5 to 35.7) |
| IP address without its last number | 0.72% | 36.2% (35.5 to 37.0) | 18.7% (18.1 to 19.4) | 4.8% (4.5 to 5.2) | 0.0% (0.0 to 0.0) | 25.6% (17.5 to 35.7) |
| Network only | 0.72% | 36.0% (35.3 to 36.8) | 18.5% (17.9 to 19.2) | 4.8% (4.4 to 5.1) | 0.0% (0.0 to 0.0) | 25.6% (17.5 to 35.7) |
| Country only | 0.72% | 41.4% (40.6 to 42.2) | 20.6% (20.0 to 21.3) | 4.1% (3.8 to 4.5) | 0.0% (0.0 to 0.0) | 30.2% (21.5 to 40.6) |
| "New country" rule, for reference (keeps countries only) | 0.72% | 98.2% (98.0 to 98.4) | 25.1% (24.4 to 25.8) | 0.1% (0.0 to 0.1) | 5.0% (4.7 to 5.4) | 80.2% (70.6 to 87.3) |

Victims with history. The threshold is reset at each level so that friction stays the same.

### Detection as the profile keeps less of the address: model at 5.00% friction

| What the profile keeps of the address | Honest logins challenged | naive | VPN (paper's pools) | VPN (per victim) | targeted (per victim) | very targeted (real takeovers) |
|---|---|---|---|---|---|---|
| Full IP address | 5.00% | 68.0% (67.3 to 68.8) | 48.0% (47.2 to 48.8) | 27.5% (26.7 to 28.2) | 0.0% (0.0 to 0.0) | 43.0% (33.1 to 53.6) |
| IP address without its last number | 5.00% | 68.0% (67.3 to 68.8) | 48.1% (47.3 to 48.9) | 27.5% (26.8 to 28.2) | 0.0% (0.0 to 0.0) | 43.0% (33.1 to 53.6) |
| Network only | 5.00% | 66.7% (65.9 to 67.5) | 46.4% (45.6 to 47.2) | 25.8% (25.1 to 26.5) | 0.0% (0.0 to 0.0) | 43.0% (33.1 to 53.6) |
| Country only | 5.00% | 63.7% (62.9 to 64.4) | 41.1% (40.3 to 41.9) | 20.2% (19.5 to 20.8) | 0.0% (0.0 to 0.0) | 41.9% (32.0 to 52.4) |
| "New country" rule, for reference (keeps countries only) | 0.72% | 98.2% (98.0 to 98.4) | 25.1% (24.4 to 25.8) | 0.1% (0.0 to 0.1) | 5.0% (4.7 to 5.4) | 80.2% (70.6 to 87.3) |

Victims with history. The threshold is reset at each level so that friction stays the same.

### Detection as the profile keeps less of the address: model at 25.00% friction

| What the profile keeps of the address | Honest logins challenged | naive | VPN (paper's pools) | VPN (per victim) | targeted (per victim) | very targeted (real takeovers) |
|---|---|---|---|---|---|---|
| Full IP address | 25.00% | 97.5% (97.2 to 97.7) | 88.1% (87.6 to 88.6) | 79.8% (79.1 to 80.4) | 5.0% (4.7 to 5.4) | 77.9% (68.1 to 85.4) |
| IP address without its last number | 25.00% | 97.5% (97.2 to 97.7) | 88.2% (87.6 to 88.7) | 79.8% (79.2 to 80.5) | 5.1% (4.7 to 5.4) | 77.9% (68.1 to 85.4) |
| Network only | 25.00% | 96.9% (96.6 to 97.2) | 86.3% (85.7 to 86.8) | 77.2% (76.5 to 77.9) | 3.3% (3.0 to 3.6) | 77.9% (68.1 to 85.4) |
| Country only | 25.00% | 95.9% (95.5 to 96.2) | 83.2% (82.6 to 83.8) | 73.1% (72.4 to 73.8) | 4.4% (4.1 to 4.8) | 75.6% (65.5 to 83.4) |
| "New country" rule, for reference (keeps countries only) | 0.72% | 98.2% (98.0 to 98.4) | 25.1% (24.4 to 25.8) | 0.1% (0.0 to 0.1) | 5.0% (4.7 to 5.4) | 80.2% (70.6 to 87.3) |

Victims with history. The threshold is reset at each level so that friction stays the same.

### What each level keeps, and how identifying it is

| What the profile keeps of the address | Distinct values kept | Values only one user ever used | Median users sharing a value | Users with a value nobody else has |
|---|---|---|---|---|
| Full IP address | 2,298,822 | 1,440,466 (62.66%) | 1 | 1,037,488 (31.40%) |
| IP address without its last number | 17,953 | 1,191 (6.63%) | 149 | 1,173 (0.04%) |
| Network only | 7,567 | 2,719 (35.93%) | 3 | 2,655 (0.08%) |
| Country only | 212 | 7 (3.30%) | 37 | 7 (0.00%) |

Over successful logins of 3,304,501 users. "Users with a value nobody else has" are users a leaked profile store would single out by address alone.

<!-- END GENERATED -->

## What this shows

1. **Dropping the last number of the address costs nothing measurable.** At every friction level and for every attacker, detection with the truncated address is within 0.1 percentage points of detection with the full address.
2. **It buys a great deal of privacy.** A store of full addresses holds 2.3 million distinct values, 63% of them used by only one person, and singles out 31% of users by address alone. Truncated, it holds 18,000 values and singles out 0.04% of users.
3. **Keeping only the network costs one to three points.** At 25% friction, detection of the per-victim VPN attacker falls from 79.8% to 77.2%, and of the paper's VPN attacker from 88.1% to 86.3%. Real takeovers are unchanged.
4. **Keeping only the country costs five to seven points against in-country attackers, and less against the rest.** At 25% friction the per-victim VPN attacker falls from 79.8% to 73.1%. Against naive attackers and the real takeovers the loss is smaller, between one and four points, and at the lowest friction a country-only model does slightly better than the full one, because it stops reacting to honest users' changes of address.
5. **The most private option is also the best one here for the commonest attack.** The "new country" rule keeps only a list of countries per user and catches 80% of the real takeovers at 0.72% friction. The model does not reach that at any privacy level, even when challenging a quarter of logins (78%).

**Recommendation.** Do not store full IP addresses in the risk profile. On this data the truncated address gives the same detection, and a profile of networks and countries gives nearly the same. Full addresses add identifying detail and add nothing to detection.

**Cautions.**

- **The addresses are synthetic.** They were generated network by network when the dataset was made, which is why truncation leaves only 18,000 blocks. On real traffic, neighbouring addresses are less tidy, so the cost of truncation could be higher than the zero measured here. The direction of the result (coarser data costs little) is consistent with the authors' own privacy study; the size should be re-measured on real data.
- **The network level is oddly identifying in this file**: 36% of networks are used by one person, more than for truncated addresses. That is also a product of how the data was generated.
- This page covers what the profile *keeps*. The service still sees the full address when a login arrives; minimisation limits what a leak or a misuse of the profile store exposes, not what the service observes.
- Only the address is reduced here. The user agent string is also identifying and is kept in full; reducing it is the obvious next step and is not measured.
