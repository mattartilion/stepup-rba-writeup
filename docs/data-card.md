# Data card

What the RBA dataset actually contains, measured from the file. Every number in the generated section below comes from a query in `src/stepup/audit.py`, run over the full dataset. One command rebuilds the Parquet files, the development sample and these tables:

```powershell
.venv\Scripts\python.exe scripts\build_data.py
```

(or `make data`). The run takes under a minute on a 12-core laptop.

## What the data is

One row per login attempt at the single sign-on service of a Norwegian telecommunications company, between 3 February 2020 and 28 February 2021. Each row has the time, a pseudonymous user id, the IP address with the country, region, city and network (ASN) derived from it, the user agent string with the browser, operating system and device type derived from it, a round-trip time, and three flags: whether the login succeeded, whether the IP address is on a list of known attack sources, and whether the service's incident response team identified the login as an account takeover.

- **Provenance:** Zenodo record [6782156](https://zenodo.org/records/6782156), version 1.0.0, file `rba-dataset.zip`, MD5 `cc1b1078b3929650e6c08678caffcc57`. Published by Wiefling, Jørgensen, Thunem and Lo Iacono with their paper "Pump Up Password Security!" (ACM TOPS, 2022, doi 10.1145/3546069).
- **Licence:** CC BY 4.0. The paper must be cited when the data is used in a publication. The authors warn that the values are artificial and the data must not be used in production systems.
- **Stored here as:** `data/logins.parquet`, with the column names and types defined once in `src/stepup/schema.py`. Nothing under `data/` is committed.

## It is synthesised, and what that breaks

The authors could not publish the real data, so they generated this file from it. Per their README, the statistical relationships the Freeman model depends on were kept: how often each value of a categorical feature occurs, for each user and globally. Everything else was regenerated.

| Regenerated | Consequence |
|---|---|
| IP addresses, generated per network after the country and network were randomly reassigned | An IP address is an opaque label. It says nothing about real geography or real networks. |
| Region and city, re-derived from the generated IP addresses | They do not match the original locations. Impossible-travel checks cannot be tested. |
| User agent strings, generated from the device type, operating system and browser | The string need not agree with the browser column beside it. |
| Timestamps, with added randomness | Order and spacing are approximate. Typing or timing behaviour cannot be studied. |
| Round-trip times, reassigned among users in the same location | Not tied to the user they sit beside. |

What survives is what a count-based model needs: which users share which values, and how common each value is.

## The file against the paper and the record

| Figure | Paper or record says | This file | Verdict |
|---|---|---|---|
| Login attempts | Paper: 31.3M. Zenodo record: "more than 33M" | 31,269,264 | Matches the paper. **The record's "33M" is wrong for this file.** |
| Successful and failed | Paper: 12.5M and 18.8M | 12,541,442 and 18,727,822 | Match |
| Users | Paper and record: 3.3M | 4,304,857 ids in total; 3,304,502 with at least one successful login | Matches only when a user means an id with a successful login |
| Logins per user | Paper: 1 to 5,972, mean 3.8, median 2 | Successful logins per user: 1 to 5,972, mean 3.8, median 2 | Match, so the paper counts successful logins |
| Account takeovers | Paper: 87 successful logins | 141 rows, 140 of them successful, across 138 users | **Does not match. Unexplained.** |
| Timestamp type | README: 64-bit integer | Date and time as text, to the millisecond | Differs, harmless |
| Round-trip time range | README: 1 to 8,600,000 ms | 8 to 223,457 ms, and 95.9% of rows have none | Differs |
| Empty device types | README: 1,526 | 1,526 | Match |

The paper figures are from sections 4 and 4.1 of the arXiv version (2206.15139).

## Numbers

<!-- BEGIN GENERATED: do not edit by hand, rerun the build script -->

Computed from `data/logins.parquet` (31,269,264 rows) by `src/stepup/audit.py`. The development sample `data/logins-sample.parquet` holds 169,497 rows: every login of a seeded 1% of users (seed 20261126).

### Gate numbers

| Measure | Count | Share |
|---|---|---|
| Total rows (login attempts) | 31,269,264 |  |
| Distinct users | 4,304,857 |  |
| Users with at least one successful login | 3,304,502 | 76.76% |
| Users with no successful login | 1,000,355 | 23.24% |
| Rows with attack IP = true | 3,096,977 | 9.90% |
| Rows with account takeover = true | 141 | 0.0005% |
| Distinct users with a takeover | 138 | 0.0032% |
| Successful logins | 12,541,442 | 40.11% |
| Failed logins | 18,727,822 | 59.89% |

### Attack IP by takeover by login result

| Attack IP | Account takeover | Login successful | Rows | Share |
|---|---|---|---|---|
| true | true | true | 76 | 0.0002% |
| true | true | false | 1 | 0.0000% |
| true | false | true | 804,415 | 2.57% |
| true | false | false | 2,292,485 | 7.33% |
| false | true | true | 64 | 0.0002% |
| false | true | false | 0 | 0.00% |
| false | false | true | 11,736,887 | 37.53% |
| false | false | false | 16,435,336 | 52.56% |

### Account takeovers in context

| Measure | Value |
|---|---|
| Takeover rows | 141 |
| Users with a takeover | 138 |
| Most takeover rows for one user | 2 |
| First takeover | 2020-02-04 13:45:50.28 |
| Last takeover | 2020-11-23 23:04:43.278 |
| Victim's earlier login attempts before a takeover row, median | 2 |
| Victim's earlier login attempts before a takeover row, maximum | 281 |
| Takeover rows with no earlier attempt by that user | 48 |
| Victim's earlier successful logins before a takeover row, median | 1 |
| Takeover rows with no earlier successful login by that user | 54 |

### Largest accounts by login attempts

| User id | Attempts | Share of all rows | Successful | Distinct IPs | Distinct countries |
|---|---|---|---|---|---|
| -4324475583306591935 | 14,025,899 | 44.86% | 4 | 2,047,733 | 227 |
| 6998943612473066845 | 70,028 | 0.22% | 2 | 4 | 1 |
| -7198559811247368245 | 6,417 | 0.0205% | 5,972 | 11 | 1 |
| -4652302824165996131 | 1,927 | 0.0062% | 1,820 | 383 | 16 |
| -2894367365566592989 | 1,613 | 0.0052% | 1,550 | 1 | 1 |

### Login attempts per user (all rows)

| Measure | Value | Share of users |
|---|---|---|
| Users | 4,304,857 |  |
| Logins per user, mean | 7.26 |  |
| Logins per user, p50 | 2 |  |
| Logins per user, p90 | 9 |  |
| Logins per user, p99 | 28 |  |
| Logins per user, maximum | 14,025,899 |  |
| Users with exactly 1 login | 1,707,596 | 39.67% |
| Users with 2 or fewer logins | 2,528,202 | 58.73% |
| Users with 5 or fewer logins | 3,514,280 | 81.64% |
| Users with 10 or fewer logins | 3,991,856 | 92.73% |

### Successful logins per user (users with at least one)

| Measure | Value | Share of users |
|---|---|---|
| Users | 3,304,502 |  |
| Logins per user, mean | 3.80 |  |
| Logins per user, p50 | 2 |  |
| Logins per user, p90 | 8 |  |
| Logins per user, p99 | 28 |  |
| Logins per user, maximum | 5,972 |  |
| Users with exactly 1 login | 1,405,387 | 42.53% |
| Users with 2 or fewer logins | 2,046,266 | 61.92% |
| Users with 5 or fewer logins | 2,755,637 | 83.39% |
| Users with 10 or fewer logins | 3,084,472 | 93.34% |

### Time span and row order

| Measure | Value |
|---|---|
| First login | 2020-02-03 12:43:30.772 |
| Last login | 2021-02-28 23:59:58.756 |
| Span in days | 391 |
| Row index range | 0 to 31,269,263 |
| Row index is unique and has no gaps | yes |
| Rows earlier in time than the row before them | 0 |

### Column profile

| Column | Type | Nulls | Null rate | Distinct values | Min to max | Top 3 values (share of rows) |
|---|---|---|---|---|---|---|
| row_index | BIGINT | 0 | 0.00% | 31,269,264 | 0 to 31269263 | all values distinct |
| login_time | TIMESTAMP | 0 | 0.00% | 31,269,085 | 2020-02-03 12:43:30.772 to 2021-02-28 23:59:58.756 | 2020-02-03 15:23:06.195 (0.0000%); 2020-02-04 16:14:06.028 (0.0000%); 2020-02-05 09:26:46.687 (0.0000%) |
| user_id | BIGINT | 0 | 0.00% | 4,304,857 |  | -4324475583306591935 (44.86%); 6998943612473066845 (0.22%); -7198559811247368245 (0.0205%) |
| rtt_ms | INTEGER | 29,993,329 | 95.92% | 9,113 | 8 to 223457 | 480 (0.0176%); 482 (0.0176%); 479 (0.0175%) |
| ip | VARCHAR | 0 | 0.00% | 3,512,330 |  | 10.3.205.197 (1.42%); 23.137.225.33 (1.03%); 10.3.205.196 (0.82%) |
| country | VARCHAR | 0 | 0.00% | 229 |  | NO (42.27%); US (27.78%); RU (5.42%) |
| region | VARCHAR | 47,409 | 0.15% | 2,638 |  | - (44.82%); Oslo County (7.40%); Viken (6.38%) |
| city | VARCHAR | 8,590 | 0.0275% | 38,885 |  | - (44.47%); Oslo (7.38%); Stavanger (1.68%) |
| asn | INTEGER | 0 | 0.00% | 12,955 | 12 to 507727 | 29695 (26.00%); 393398 (23.44%); 15599 (5.32%) |
| user_agent | VARCHAR | 0 | 0.00% | 420,952 |  | ZipppBot/0.11 (ZipppBot; https://github.com/das-group/rba-dataset; webmaster@zippp.net) (4.94%); Mozilla/5.0  (Macintosh; Intel Mac OS X 11… |
| browser | VARCHAR | 0 | 0.00% | 4,549 |  | ZipppBot 0.11 (5.32%); Chrome Mobile 81.0.4044 (4.59%); Chrome 84.0.4147.338.339 (2.76%) |
| os | VARCHAR | 0 | 0.00% | 653 |  | iOS 11.2.6 (14.09%); Mac OS X 10.14.6 (14.03%); iOS 13.4 (12.14%) |
| device_type | VARCHAR | 1,526 | 0.0049% | 5 |  | mobile (62.82%); desktop (25.37%); bot (6.49%) |
| login_successful | BOOLEAN | 0 | 0.00% | 2 |  | false (59.89%); true (40.11%) |
| is_attack_ip | BOOLEAN | 0 | 0.00% | 2 |  | false (90.10%); true (9.90%) |
| is_account_takeover | BOOLEAN | 0 | 0.00% | 2 |  | false (100.00%); true (0.0005%) |

### Oddities

| Oddity | Count | Share | First reported by |
|---|---|---|---|
| IP address in 10.0.0.0/8 (private) | 7,291,335 | 23.32% | Authors' README |
| IP address in 10.0.0.0/8 that is also flagged as an attack IP | 506,460 | 1.62% | This audit |
| IP address in another private, loopback, link-local, shared, multicast or reserved range | 0 | 0.00% | This audit |
| IP address missing or not a valid dotted IPv4 address | 0 | 0.00% | This audit |
| Distinct IP addresses seen with more than one country | 1 | 0.0000% of distinct IPs | This audit |
| Distinct IP addresses seen with more than one ASN | 1 | 0.0000% of distinct IPs | This audit |
| ASN at or above 500,000 (not real) | 1,457,824 | 4.66% | Authors' README |
| ASN above the README's stated maximum of 600,000 | 0 | 0.00% | This audit |
| ASN equal to 0 | 0 | 0.00% | This audit |
| ASN in the private-use range 64512-65534 | 0 | 0.00% | This audit |
| ASN missing | 0 | 0.00% | This audit |
| Country missing | 0 | 0.00% | This audit |
| Country not a two-letter uppercase code | 0 | 0.00% | This audit |
| Round-trip time missing | 29,993,329 | 95.92% | This audit |
| Round-trip time outside the README's range 1-8,600,000 ms | 0 | 0.00% | This audit |
| Device type empty (README says 1,526) | 1,526 | 0.0049% | Authors' README |
| Region is the placeholder '-' | 14,013,381 | 44.82% | This audit |
| City is the placeholder '-' | 13,904,552 | 44.47% | This audit |
| Region empty | 47,409 | 0.15% | This audit |
| City empty | 8,590 | 0.0275% | This audit |
| Rows that repeat an earlier row in every column except the index | 0 | 0.00% | This audit |
| Repeated row index values | 0 | 0.00% | This audit |
| Rows earlier in time than the row before them | 0 | 0.00% | This audit |
| Account takeover rows where the login failed | 1 | 0.0000% | This audit |

### Development sample

| Measure | Value |
|---|---|
| Rows | 169,497 |
| Users | 42,873 (1.00% of all users) |
| Account takeover rows | 0 |
| Attack IP rows | 14,502 |
| Contains the largest account | no |

<!-- END GENERATED -->

## Oddities the tables do not show

- **One user id is not a user.** The largest account has 14 million rows, 45% of the file, from over 2 million IP addresses in 227 countries, and only 4 of its attempts succeeded. The authors' README does not mention it. The paper says three quarters of failed attempts had no correct username; three quarters of 18.7M is 14.0M. So this id is very probably the bucket for attempts against usernames that do not exist. That reading is an inference, not something the authors state.
- **The second-largest account** has 70,028 attempts from 4 IP addresses and 2 successes, which looks like one sustained guessing run against a single account.
- **An attack-IP flag on a made-up address.** 506,460 rows carry both a 10.x filler address and the attack-IP flag. The flag was evidently carried over from the original address, so it is a property of the row, not of the address shown.
- **Not checked:** whether the 229 country codes are all assigned ISO 3166 codes. All of them have the right format (two capital letters).

## What this means for the model

1. **Handle the placeholder account before anything else.** Left in, it is one "user" with 45% of the data and a history covering most of the world, which would distort any per-user statistic. It should be excluded from per-user profiles. Whether its rows still count towards global statistics is a modelling decision for phase 3, to be checked against the authors' notebook.
2. **Build profiles from successful logins.** That is the paper's own unit: its user count and logins-per-user figures only match the file when failed attempts are left out. A failed attempt is not evidence of how the real user signs in.
3. **Most users have almost no history.** 62% of the users who ever signed in did so twice or less, and 43% did so once. For them the score rests mostly on global statistics, so results must be reported by history length, not as one average.
4. **Use country, network and the user agent fields; leave out region, city and round-trip time.** Region and city are a placeholder in 45% of rows and are synthetic anyway. Round-trip time is missing in 96% of rows.
5. **Treat IP addresses as labels.** 23% of rows have a filler 10.x address. Counting still works. The phase 5 privacy test that truncates the IP address needs care: the addresses were generated per network, so what truncation groups together is partly a product of the generator.
6. **Time order is clean.** Rows are sorted by time with no gaps or duplicates, so "train on the past, score the future" needs no repair.
7. **The development sample has no takeovers.** With 141 takeover rows among 4.3 million user ids, a 1% sample of users happened to catch none, and it does not contain the placeholder account either. It is for developing and timing code. Anything that touches the takeover labels or the placeholder account must run on the full file.
8. **Call it 31.3 million logins.** The file and the paper both say 31.3 million. The Zenodo record's description says "more than 33M", which is wrong for this file.

## Recommendation on the phase 6 gate

The decision is Matthew's. The evidence:

- There are **141 labelled takeover rows across 138 users**, in 31.3 million rows. That is about one positive in 220,000.
- **They stop in November 2020.** The last three months of data contain none, so a plain "train early, test late" split would leave the test period with no positives.
- **54 of the 141 have no history to compare against:** the victim has no earlier successful login in the data. On those rows a per-user model has nothing to work with, whatever its design.
- **The label count does not match the paper** (141 against 87), and the synthesis regenerated the features on those rows. How faithfully the released takeover rows reflect the real incidents is unknown.
- The attack-IP flag is plentiful (3.1 million rows) but is no substitute: it describes the source address, it already feeds the Freeman model, and most rows that carry it are failed logins.

**Recommendation: do phase 6, in a deliberately small form, and report it as exploratory.**

- **Model:** logistic regression over a handful of Freeman sub-scores (at most five or six inputs), not gradient boosting over raw features. With 141 positives, a common rule of thumb of ten or more positives per fitted parameter allows very few parameters, and a flexible model would memorise the positives.
- **Evaluation:** repeated cross-validation with folds split by user, so no user appears on both sides, and with profiles always built only from logins earlier than the one being scored. Report detection at fixed step-up rates with bootstrap confidence intervals. With 141 positives, each one moves the detection rate by 0.7 percentage points, so intervals will be wide and must be shown.
- **Comparison:** against the plain Freeman score on the same folds. "No measurable gain" is an acceptable and reportable result.
- **Not recommended:** training on the simulated attackers and testing on them. That measures how well the model learns the simulator, not how well it detects attacks.

If the appetite is for a clean headline only, the alternative is to skip phase 6 and say why: 141 labels of uncertain fidelity. The project stands without it.
