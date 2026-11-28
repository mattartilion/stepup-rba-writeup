# Model card: StepUp risk score

A short, honest description of the model in this repository: what it is, what it was measured on, where it works and where it does not. Every figure links to the page that computes it.

## What it is

| | |
|---|---|
| Model | The Freeman et al. risk score for a sign-in (NDSS 2016), as specified by Wiefling et al. (ACM TOPS 2022) and their reference notebook |
| Type | A statistical score computed from counts. Nothing is trained: the only fitted quantities are counts of what each user, and everyone, has signed in with before |
| Input | One sign-in whose password was correct: user, IP address with its network and country, user agent with its browser, operating system and device type |
| Output | A risk score (a ratio, kept as a natural logarithm) split into three parts: IP address, user agent, and how rarely the user signs in |
| State | Per user and globally, how many earlier successful logins had each value |
| Code | `src/stepup/freeman.py`, written from scratch; the decision policy around it is `src/stepup/service.py` |
| Version | The repository's commit. No weights exist to version |
| Licence | Code: MIT. Dataset: CC BY 4.0, not for production use |

The score asks, for each feature, how much more common this value is in the world than in this user's own history, and multiplies the answers. A value the user always signs in with gives a small ratio; a value they have never used gives a large one. The weights that combine an address with its network and country, and a user agent with its parts, are the ones the authors published. See [Freeman model](freeman.md).

**Fidelity.** The implementation reproduces the authors' reference notebook to rounding error (largest relative difference 1.4e-15 on a shared fixture) and the 24 scores the notebook itself prints. One deliberate difference: the notebook counts some values over the whole dataset, including logins later than the one being scored; every result here uses only the past.

## Intended use

- **Research and teaching:** studying what risk-based authentication detects, what it costs honest users, and what it stores about them.
- **As a design reference:** the [service](service.md) shows a policy that follows from the measurements. It is a demonstration, not a product.

## Not intended for

- **Production use.** The dataset's authors state that it must not be used in production systems: its feature values are synthesised.
- **Use as an authenticator, or as the only control.** NIST SP 800-63B-4 treats a risk signal as an addition to authentication. A high score should ask for another factor; it is not evidence of who someone is.
- **Denying access on the score alone.** At observed attack rates nearly every alert is an honest user ([efficacy](efficacy.md)).
- **Judging people.** The score measures how unusual a sign-in is for an account. It says nothing about the person.

## Data

| | |
|---|---|
| Source | "Login Data Set for Risk-Based Authentication", Zenodo record 6782156 |
| Origin | Synthesised from the login history of a large single sign-on service in Norway, February 2020 to February 2021 |
| Size | 31,269,264 login attempts; 12,541,438 successful logins scored, 9,236,937 of them by a user with at least one earlier successful login |
| Labels | 141 rows marked as account takeover. 140 are scored; 86 hit an account with history |
| Known oddities | One placeholder account holds 45% of rows and is excluded. The label count does not match the paper's 87. Addresses, user agents and times were regenerated, so real geography and timing are not preserved |

Full audit: [data card](data-card.md).

## How it was evaluated

Every login is replayed in time order and scored against strictly earlier successful logins only, so no result uses the future ([rule baselines](baselines.md) describes the harness). A model has no single verdict, only a threshold, so results are given as detection at a stated **friction**: the share of honest logins by users with history that are challenged. Simulated attackers are choices of login features, injected at about 20,000 honest moments and scored without entering any history ([red team](red-team.md)).

## Results

Detection for victims with history. "Rule" is the one-line rule "the user has never signed in from this country", which challenges 0.72% of honest logins.

| Attacker | What they know | Rule (0.72% friction) | Model at 0.72% | Model at 25% (every 4th login) |
|---|---|---|---|---|
| Real takeovers (86) | unknown | 80% | 26% | 78% |
| Naive | nothing | 98% | 36% | 98% |
| VPN, paper's pools | the service's main country | 25% | 19% | 88% |
| Targeted, paper's pools | main country, common networks and devices | 25% | 16% | 90% |
| VPN, per victim | this victim's country | 0.1% | 5% | 80% |
| Targeted, per victim | this victim's country, network and device | 5% | 0% | 5% |
| Session theft | everything; the login is the victim's own | 1% | 1% | 28% |

Sources: [Freeman model](freeman.md), [red team](red-team.md).

- **Against the published claim.** The paper reports blocking 99% of VPN and targeted attackers for a re-authentication about every 4th login. Here, with attackers built from the paper's description and friction measured in the paper's own unit, that takes a re-authentication every 1.7 logins. The model is reproduced; that result is not, and the cause is not isolated.
- **Efficacy at real attack rates.** The dataset has 9.3 labelled takeovers per million logins. The rule raises about 7,200 alerts per million to catch 7.5 of them: 964 honest users challenged per attack caught. The model at 25% friction raises 250,000 ([efficacy](efficacy.md)).
- **A learned alternative.** A logistic regression over the same three parts, cross-validated by user, catches 68 of 86 at 0.72%. It rediscovers the rule and loses most of the model's detection of in-country attackers ([challenger](challenger.md)).

## Who pays the friction

At the same total friction the model and the rule challenge different people ([friction](friction.md)):

- **New users.** With one earlier login the model at 5% challenges 15% of logins; with six or more, 0.6%.
- **Device type.** At 5% friction the model challenges 5.9% of mobile logins and 3.8% of desktop logins.
- **A first login** has nothing to compare with and is always treated as unusual.
- **Not measurable here:** VPN users and travellers. The dataset does not mark them, and its geography is synthetic.

## Privacy

The profile store is personal data. Storing addresses without their last number costs no measurable detection and reduces the users that a leaked store would single out by address from 31% to 0.04% ([privacy](privacy.md)). The service stores addresses that way. User agents are stored whole; reducing them was not tested.

## Limitations and known failure modes

1. **An attacker who imitates the victim's network and device is not detected** (5% at a challenge every 4th login), and one who holds the victim's session scores exactly like the victim. Those need a phishing-resistant factor and session binding, not a better score.
2. **Profile poisoning.** If every successful login updates the profile, an attacker's second login already looks familiar. The service updates the profile only from sign-ins that were allowed or that passed a challenge.
3. **A third of labelled takeovers hit accounts with no history,** where no profile-based method can help.
4. **Eighty-six labelled takeovers with history.** Each one moves a result by more than a percentage point; intervals are wide (80% is 71% to 87%).
5. **Synthesised data, one service, one country, one year.** Thresholds and rates will not transfer. Impossible travel and typing rhythm cannot be tested on this data at all.
6. **Simulated attackers encode assumptions.** Each generator states what the attacker is given; all are in `src/stepup/attackers.py`.
7. **One random seed** for the attack simulation. Sampling intervals are reported; variation across seeds is not.

## Reproducing it

From a fresh clone, `.\reproduce.ps1` (or `make all`) downloads the dataset, rebuilds every page and prints the headline table. See the [README](../README.md).

## References

- D. Freeman, S. Jain, M. Dürmuth, B. Biggio, G. Giacinto. "Who Are You? A Statistical Approach to Measuring User Authenticity." NDSS 2016.
- S. Wiefling, P. R. Jørgensen, S. Thunem, L. Lo Iacono. "Pump Up Password Security! Evaluating and Enhancing Risk-Based Authentication on a Real-World Large-Scale Online Service." ACM TOPS, 2022.
- NIST SP 800-63B-4, Digital Identity Guidelines: Authentication and Authenticator Management.
