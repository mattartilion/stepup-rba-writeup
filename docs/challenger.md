# Challenger model

A small supervised model, trained on the labelled takeovers, set against the Freeman model and the simplest rule. This phase is exploratory by design: there are 86 labelled takeovers with history, which is enough to ask a narrow question and not enough to build on.

```powershell
.venv\Scripts\python.exe scripts\build_challenger.py
```

(or `make challenger`). It reuses the scores saved by the red-team build, so it takes under a minute after that build has run, and about ten minutes otherwise.

## The question

The Freeman model multiplies three parts together: an IP address ratio, a user agent ratio and a user term. Their weights were set by its authors and never fitted to an attack. [Phase 3](freeman.md) found that on the real takeovers the IP part alone does far better than the three combined. So: if the same parts are re-weighted by learning from the labelled takeovers, how much is recovered, and does anything beat the one-line rule?

## The model

Logistic regression with five inputs and an intercept:

1. the IP address ratio (log)
2. the user agent ratio (log)
3. the user term (log)
4. a flag: the IP address was never seen at any level for this user
5. a flag: the user agent was never seen at any level for this user

The two flags are there because the Freeman score fixes a never-seen feature at exactly 4, which hides "never seen" inside a number that also means other things. Inputs are standardised; a ridge penalty of 1 keeps the coefficients modest. Nothing more flexible was tried: with 86 positives, a common rule of thumb allows about eight fitted parameters, and this uses six.

It is fitted from scratch in NumPy (Newton's method with step-halving) on every takeover and a weighted sample of 200,000 honest logins, the weights set so the fitted probabilities keep the true base rate. The code is `src/stepup/challenger.py`.

## How it is kept honest

- **Folds are split by user.** Five folds, repeated five times with different splits. No user's logins are on both the training and the test side.
- **Every input is free of look-ahead**, because each is a Freeman part computed from strictly earlier logins.
- **Scaling and weights are learned on the training side only.**
- **Thresholds come from held-out honest logins, fold by fold**, and the Freeman model and the IP ratio are thresholded on the same folds in the same way.
- **What this does not fix:** the folds are random over users, not split in time, so a model is partly trained on takeovers that happened after the ones it is tested on. No labelled takeover falls in the last three months of the data, so a split in time would leave nothing to test on.

## Results

<!-- BEGIN GENERATED: do not edit by hand, rerun the build script -->

Computed by `src/stepup/challenger.py` from the scores of the red-team pass over `data/logins.parquet`: 9,236,937 logins by users with history, 86 of them labelled takeovers.

![Held-out detection of real takeovers against challenge rate for the challenger, the Freeman model and the rule](challenger-chart.svg)

### Headline: real takeovers detected on held-out users

| Scorer | At 0.72% friction | At 5.00% friction | At 25.00% friction |
|---|---|---|---|
| Challenger (learned weights) | 68.0 of 86 (79%), repeats 68 to 68, interval 69% to 86% | 70.8 of 86 (82%), repeats 70 to 72, interval 73% to 89% | 78.0 of 86 (91%), repeats 78 to 78, interval 83% to 95% |
| Freeman model (fixed weights) | 22.4 of 86 (26%), repeats 22 to 23, interval 18% to 36% | 37.0 of 86 (43%), repeats 37 to 37, interval 33% to 54% | 67.0 of 86 (78%), repeats 67 to 67, interval 68% to 85% |
| IP address ratio alone | 59.2 of 86 (69%), repeats 47 to 68, interval 58% to 77% | 68.0 of 86 (79%), repeats 68 to 68, interval 69% to 86% | 72.0 of 86 (84%), repeats 72 to 72, interval 75% to 90% |
| "New country" rule (nothing learned) | 69 of 86 (80%), interval 71% to 87% | fixed at its own rate | fixed at its own rate |

5 repeats of 5-fold cross-validation with folds split by user. Each cell is the mean number of takeovers detected across repeats, the lowest and highest repeat, and a 95% Wilson interval on the mean. Every scorer is thresholded the same way: per fold, on that fold's held-out honest logins.

### What the challenger learned

| Input | Mean coefficient | Spread across fits | Sign stable (mean beyond two spreads) |
|---|---|---|---|
| IP address ratio (log) | -0.57 | 0.08 | yes |
| User agent ratio (log) | +0.29 | 0.05 | yes |
| User term (log) | -0.34 | 0.07 | yes |
| IP address never seen at any level | +0.62 | 0.02 | yes |
| User agent never seen at any level | +0.05 | 0.04 | no |

Coefficients are for standardised inputs, so they can be compared: each is the change in log-odds for one standard deviation of that input. Mean and spread over the 25 fits. The Freeman model is the special case where the first three are fixed in proportion to each input's own spread and the two flags are zero.

### Calibration: takeovers the challenger predicts against takeovers observed (held-out, first repeat)

| Logins, ranked by held-out score | Logins | Takeovers predicted | Takeovers observed |
|---|---|---|---|
| Riskiest 0.01% of logins | 923 | 2.5 | 2 |
| Next, to 0.1% | 8,313 | 14.0 | 13 |
| Next, to 1% | 83,133 | 52.0 | 53 |
| Next, to 10% | 831,324 | 5.2 | 7 |
| The remaining 90% | 8,313,244 | 11.9 | 11 |
| All | 9,236,937 | 85.6 | 86 |

Predicted is the sum of the model's probabilities in the band. A calibrated model predicts about what is observed.

### The challenger against simulated attackers it was not trained on

| Attacker | Attacks | Challenger at 0.72% | Freeman at 0.72% | Challenger at 5.00% | Freeman at 5.00% | Challenger at 25.00% | Freeman at 25.00% |
|---|---|---|---|---|---|---|---|
| naive | 14,935 | 98.21% | 36.29% | 98.41% | 68.03% | 99.10% | 97.50% |
| VPN (paper's pools) | 14,935 | 24.77% | 18.71% | 25.41% | 48.05% | 37.98% | 88.12% |
| targeted (paper's pools) | 14,935 | 25.09% | 16.23% | 25.68% | 45.14% | 38.73% | 90.18% |
| VPN (per victim) | 14,935 | 0.15% | 4.86% | 6.26% | 27.46% | 30.51% | 79.77% |
| targeted (per victim) | 14,935 | 0.07% | 0.00% | 2.35% | 0.00% | 12.72% | 5.00% |
| session theft | 14,935 | 0.78% | 0.96% | 4.69% | 6.47% | 23.03% | 28.09% |

Trained once on all labelled takeovers with history, then applied to the red team's attacks on victims with history. It has never seen a simulated attack, so this shows what learning from the real takeovers does and does not carry over.

<!-- END GENERATED -->

## What this shows

1. **Learning the weights recovers what the fixed weights lose.** At 0.72% friction the challenger detects 68 of 86 held-out takeovers, against 22 for the Freeman model with its fixed weights. At a challenge every 4th login it detects 78 against 67. The parts were always informative; the published combination of them is what fails on these attacks.
2. **It does not beat the one-line rule.** "New country" detects 69 of 86 at the same 0.72%. The challenger's 68 is the same result reached with a trained model, a cross-validation and five inputs. The intervals overlap almost entirely.
3. **What it learned is, in effect, the rule.** The largest and most stable coefficient is the flag "IP address never seen at any level", which means a new country. The user agent gets a small weight, and its never-seen flag gets none that is stable across fits.
4. **It is calibrated.** On held-out users the probabilities add up to the takeovers observed, band by band: 52 predicted and 53 observed in the top 1% of logins, 85.6 predicted and 86 observed overall.
5. **Learning from the real takeovers makes the model worse at everything else.** Against the in-country attackers of the red team, the challenger at a challenge every 4th login catches 31% to 39%, where the Freeman model catches 80% to 90%. It has learned what the labelled attackers looked like, which was "from abroad", and has unlearned the Freeman model's sensitivity to an unfamiliar address inside the country. A model trained on yesterday's attackers is fitted to yesterday's attackers.
6. **So the three options are not ranked; they cover different attackers.** The rule, or the challenger, for untargeted attackers at almost no friction. The Freeman model for in-country attackers at high friction. Nothing here for an attacker who imitates the victim's network and device, or who holds the session.

**Is the gate decision vindicated?** Yes, as a limit on what to claim. The exercise was worth running because it separates two explanations for phase 3's result: the Freeman parts are fine, and their fixed weights are not suited to these attacks. It does not justify shipping a supervised model: on 86 labels it rediscovers a rule that needs no training, and it trades away detection of attackers that were not in its training data.

**Cautions.** Eighty-six positives: every figure moves by more than a percentage point per takeover. The labels do not match the paper's count (141 rows against 87) and their features were regenerated when the data was synthesised. The folds are not split in time. The IP-ratio-alone row swings between repeats at 0.72% because its top score is shared by about 0.69% of honest logins, so whether a fold's threshold includes that group depends on the fold.
