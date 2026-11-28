# Scoring service

The evaluation, turned into something that answers one request: send a sign-in whose password was correct, get back **allow**, **step-up** or **deny**, with the reasons. It is a research reproduction built on a dataset that must not be used in production; the point is to show what the earlier findings mean for a design, and how fast the model is.

## Run it

```powershell
.venv\Scripts\python.exe scripts\serve.py
```

(or `make serve`). It warms up on the 1% development sample in a few seconds and answers on `http://127.0.0.1:8000`, with interactive documentation at `/docs`. Add `--full` to warm up on all 31 million logins, which takes a few minutes. It listens on this machine only and has no authentication of its own: it is meant to sit behind the login system that calls it.

```powershell
$signIn = @{ user_id = 42; ip = "84.52.1.9"; country = "NO"; asn = 2119; user_agent = "Mozilla/5.0 (X11; Linux)"; browser = "Firefox 70.0"; os = "Linux"; device_type = "desktop" } | ConvertTo-Json
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/assess -ContentType application/json -Body $signIn -TimeoutSec 10
```

The answer names the decision, why it was not simply allowed, and the score taken apart. This is a real answer, for a user with two earlier sign-ins from Norway who now arrives from another country:

```json
{
  "ticket": "3ff08198407f49849b1b71b11b90a619",
  "decision": "step-up",
  "causes": ["the user has never signed in from this country"],
  "log_score": 0.967,
  "reasons": [
    {"part": "IP address without its last number", "log_ratio": 1.386, "times_riskier": 4.0},
    {"part": "user agent", "log_ratio": -1.051, "times_riskier": 0.35},
    {"part": "how rarely this user signs in", "log_ratio": 0.631, "times_riskier": 1.88}
  ],
  "earlier_logins": 2,
  "remembered": false
}
```

(numbers shortened). The parts multiply: 4.0 x 0.35 x 1.88 is the risk score, and `log_score` is its natural logarithm. Here the score alone is below the step-up threshold; the rule is what asks for the challenge. `remembered` is false because a challenged sign-in does not join the profile until its outcome is reported:

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:8000/assessments/3ff08198407f49849b1b71b11b90a619/outcome -ContentType application/json -Body '{"challenge_passed": true}' -TimeoutSec 10
```

| Endpoint | What it does |
|---|---|
| `POST /assess` | Decides one sign-in. An allowed sign-in joins the user's profile at once. |
| `POST /assessments/{ticket}/outcome` | Reports how a step-up went: `{"challenge_passed": true}`. Only a passed challenge joins the profile. |
| `GET /health` | How many users and logins the profiles hold, the thresholds, and which features are stored. |

The caller supplies the country and network of the address and the browser, operating system and device type of the user agent, as the dataset does. The service has no lookup tables of its own.

## The policy, and where each part comes from

1. **A first sign-in is always a step-up.** There is nothing to compare it with. A third of the labelled takeovers hit accounts with no history ([rule baselines](baselines.md)), and no profile can tell those apart.
2. **A sign-in from a country the user has never used is a step-up.** This one rule catches 80% of the labelled takeovers for a challenge on 0.72% of honest logins, which the model does not match at any similar cost ([Freeman model](freeman.md)).
3. **A sign-in whose risk score is in the top 5% of honest logins is a step-up.** The model is what sees an attacker inside the victim's country, where the rule is blind ([red team](red-team.md)). Five per cent is a setting, not a finding: raise it to buy more detection of those attackers with more friction.
4. **A sign-in whose risk score is in the top 0.01% of honest logins is denied.** Denial is deliberately rare. At realistic attack rates nearly every alert is a false one ([efficacy](efficacy.md)), so the score cannot justify locking people out; a step-up lets an honest user through.
5. **The profile learns only from sign-ins that were trusted:** allowed, or challenged and passed. Ungated, an attacker teaches the profile their own device in one login ([red team](red-team.md), profile poisoning). The outcome endpoint exists for this.
6. **The address is stored without its last number.** That costs no measurable detection and removes most of what a leaked profile store would reveal ([privacy](privacy.md)). The full address is read from the request, used to derive the stored value, and dropped.

Both rates are settings: `STEPUP_STEP_UP_RATE` and `STEPUP_DENY_RATE`. The thresholds are then set from honest traffic during warm-up, never by hand.

## What it does on the dataset

One command warms the engine up on the full dataset, applies the policy to every login, times it, and regenerates everything in this section (about five minutes):

```powershell
.venv\Scripts\python.exe scripts\build_service.py
```

(or `make service`).

<!-- BEGIN GENERATED: do not edit by hand, rerun the build script -->

Computed by `src/stepup/service.py` after warming the engine up on `data/logins.parquet`: 12,541,438 successful logins by 3,304,501 users, replayed in about 4 minutes. The latency table changes a little from run to run and from machine to machine; the others do not.

### What the default policy decides

| Logins | Count | allow | step-up | deny |
|---|---|---|---|---|
| Honest, user has history | 9,236,851 | 94.59% | 5.40% | 0.01% |
| Labelled takeover, victim has history | 86 | 17 of 86 | 69 of 86 | 0 of 86 |
| First successful login of a user | 3,304,501 | 0.00% | 100.00% | 0.00% |

Each successful login in the file, decided by the policy against the history before it. A first login is always a step-up, whoever makes it.

### What triggers a challenge or a denial

| Trigger | Honest logins with history | Labelled takeovers |
|---|---|---|
| "New country" rule only | 0.41% | 32 of 86 |
| Risk score only | 4.69% | 0 of 86 |
| Both | 0.30% | 37 of 86 |
| Risk score at the deny threshold | 0.01% | 0 of 86 |

### Thresholds

| Decision | Honest logins with history the model may send there | Natural-log score at or above |
|---|---|---|
| step-up | 5.00% | 1.66 (a score of 5.24) |
| deny | 0.01% | 4.85 (a score of 127) |

Thresholds belong to the profiles they were set on: warm the service up on other data and they change.

### Latency (microseconds)

| Measured | Requests | 50th percentile | 95th percentile | 99th percentile | Slowest |
|---|---|---|---|---|---|
| Engine: one assessment | 20,000 | 16 | 26 | 64 | 1,275 |
| HTTP: POST /assess, with validation and JSON | 2,000 | 1,542 | 1,891 | 2,088 | 3,168 |

One process, one request at a time, on the machine that built this page. The HTTP rows go through the web framework in the same process, without a network.

<!-- END GENERATED -->

## Reading the numbers

1. **The whole policy challenges 5.4% of honest logins with history and catches 69 of the 86 labelled takeovers.** Nothing is denied among them.
2. **Every one of those 69 is caught by the "new country" rule.** The risk score at 5% adds 4.7 points of friction and not one more real takeover. On this dataset's labelled attacks the model is all cost.
3. **What the model's 4.7 points buy is not in this table.** They are for the attacker inside the victim's country, whom the rule cannot see: the red team's simulation puts the model at 5% friction at 28% to 48% of those attackers caught ([red team](red-team.md)). Whether that is worth challenging one honest login in twenty is the operator's decision, and `STEPUP_STEP_UP_RATE=0` turns the model's challenges off.
4. **Denial touches one honest login in 10,000 and no labelled takeover.** It is there as a place for a hard limit, not because the score earns it.
5. **Scoring is not the bottleneck.** The engine answers in tens of microseconds; nearly all of an HTTP request's time is the web framework. Warm-up is the cost: about four minutes and several gigabytes of memory for the full dataset, because everything is held in Python dictionaries.

## What this does not do

- **It is not an authenticator.** NIST SP 800-63B-4 treats a risk signal as an addition to authentication, never a replacement. The step-up factor decides what the control is worth.
- **It does not stop session theft or a careful imitator.** An attacker who arrives with the victim's own session, or who matches the victim's network and device, scores like the victim ([red team](red-team.md)). Those need a phishing-resistant factor and session binding.
- **It keeps everything in memory** and loses it on restart. A real deployment needs a store, and the profile store is itself personal data to protect ([privacy](privacy.md)).
- **The warm-up remembers every past login**, as the evaluation does, including the labelled takeovers. The gate on what a profile learns applies from the first live request.
- **Its thresholds are only as good as its honest traffic.** They are set on synthesised data from one service in one country.
