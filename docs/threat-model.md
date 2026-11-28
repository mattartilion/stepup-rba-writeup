# Threat model

StepUp models a risk engine that sits beside password login on a web single sign-on service. For each sign-in it compares the IP address, network and device with the account's history and returns one of three decisions: allow, step up to a stronger factor, or deny. This page states what that engine is trusted to do, and what it is not.

## Assets

| Asset | Why it matters |
|---|---|
| User accounts and the data behind them | The thing an attacker wants. In the source service this was cloud storage and billing data. |
| Per-user login history (the profile) | It decides every future score. Whoever can write to it can teach the model what "normal" is. It is also personal data: IP addresses and device details. |
| Global statistics and the attack-IP list | They set how attacker-like a value looks. Stale or manipulated counts shift every user's score. |
| Thresholds | They set the trade between attacks missed and honest users challenged. |
| Honest users' time and access | A wrong step-up costs effort; a wrong deny locks a real user out. Friction is a harm, not just a nuisance. |

## Attackers

The first four are the attacker models of Wiefling et al. (2022), in order of how well they imitate the victim. The last two are StepUp's additions.

| Attacker | Knows | Does |
|---|---|---|
| **Naive** | The password, nothing about the victim | Signs in from an IP address anywhere in the world, with a random or a popular user agent. |
| **VPN** | The victim's country | Signs in from an IP address in that country, with a popular user agent. |
| **Targeted** | The victim's location, device and browser | Uses an IP address and user agent the victim would plausibly use. |
| **Very targeted** | Everything gathered about one victim, possibly with access to their device or network | Attacks once. In the paper this is a replay of the 87 confirmed account takeovers. |
| **Session theft** | Nothing needed: the victim signs in for them | Relays the sign-in through a phishing proxy and reuses the session cookie. The risk engine scored the victim's real login, or sees the victim's own features. |
| **Profile poisoning** | How the model learns | Signs in repeatedly with stolen credentials so that their own device and network become part of the victim's profile, lowering later scores. |

## Trust boundaries

1. **Client to service (the internet).** Everything the client sends is attacker-controlled. The user agent string is free text and can be copied exactly. The source IP is harder to forge but easy to choose: a VPN or proxy picks the country and often the network.
2. **Service to risk engine.** The engine trusts the service to report the observed IP and headers honestly. Country and network are derived from the IP on the server side, so they are only as good as the IP.
3. **Risk engine to profile store.** The engine trusts that history is real. That trust is only justified if a login is written to the profile after it has been authenticated, not when it is attempted.
4. **After the decision.** The engine sees sign-ins. A session cookie used after the sign-in is outside its view.

## What the score can and cannot do

**It can** raise the cost of using a stolen password. An attacker with valid credentials but the wrong network or device gets challenged or blocked, without a second factor being demanded on every login. It degrades in order: strong against the naive attacker, weaker with each step towards the very targeted one, because each step copies more of the features the score reads.

**It cannot:**

- **Authenticate anyone.** NIST SP 800-63B-4 treats these signals as an add-on to authentication, never a replacement for a factor. A low score is absence of evidence, not proof of identity.
- **Stop session theft.** The attacker either arrives after the decision or presents the victim's own features. The fix is a phishing-resistant factor and session binding, not a better score.
- **Stop an attacker who copies every feature.** Features are observations of the client, not secrets.
- **Protect an account with no history.** A new user's profile is empty, so the score rests on global statistics alone.
- **Do better than its step-up factor.** A step-up to push approval can be worn down by repeated prompts; a step-up to an emailed code fails if the mailbox is already compromised.
- **Defend its own training data** unless profile updates are gated on a completed, authenticated login. Poisoning is a property of how the engine learns, so it needs its own control.

## MITRE ATT&CK mapping

IDs and names confirmed against attack.mitre.org on 2026-11-26.

| Technique | Name | Where it appears here |
|---|---|---|
| [T1110.004](https://attack.mitre.org/techniques/T1110/004/) | Brute Force: Credential Stuffing | Naive and VPN attackers: breached passwords replayed at scale. |
| [T1110.003](https://attack.mitre.org/techniques/T1110/003/) | Brute Force: Password Spraying | Naive and VPN attackers: a few common passwords across many accounts. |
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Targeted and very targeted attackers, and the outcome of every successful attack: a login with correct credentials. |
| [T1621](https://attack.mitre.org/techniques/T1621/) | Multi-Factor Authentication Request Generation | An attack on the step-up itself: repeated prompts until the user approves one. |
| [T1557](https://attack.mitre.org/techniques/T1557/) | Adversary-in-the-Middle | Session theft: the phishing proxy that relays the victim's sign-in. |
| [T1539](https://attack.mitre.org/techniques/T1539/) | Steal Web Session Cookie | Session theft: taking the cookie issued after the sign-in. |
| [T1550.004](https://attack.mitre.org/techniques/T1550/004/) | Use Alternate Authentication Material: Web Session Cookie | Session theft: reusing that cookie, with no sign-in for the engine to score. |

Two mappings are looser and are marked as such. The VPN attacker's choice of exit country has no exact technique; the nearest is [T1090](https://attack.mitre.org/techniques/T1090/) Proxy, which ATT&CK files under command and control rather than initial access. Profile poisoning has no ATT&CK Enterprise technique; the nearest is AML.T0020 Poison Training Data in MITRE ATLAS, a separate knowledge base for attacks on machine learning systems.

## Limits of this model

The dataset is synthesised, so its IP addresses carry no real geography: impossible-travel checks cannot be tested on it and are out of scope. The attacker models are simulations built from the paper's definitions, so results show how the model responds to those definitions, not to every real attacker. Insider threats, compromise of the risk engine's own infrastructure, and denial of service through deliberate lockout are out of scope.

## Sources

- Wiefling, Jørgensen, Thunem, Lo Iacono. "Pump Up Password Security!" ACM TOPS, 2022. [arXiv:2206.15139](https://arxiv.org/abs/2206.15139). Attacker models from section 5.
- Freeman, Jain, Dürmuth, Biggio, Giacinto. "Who Are You? A Statistical Approach to Measuring User Authenticity." NDSS 2016.
- NIST SP 800-63B-4, Digital Identity Guidelines: Authentication and Authenticator Management.
