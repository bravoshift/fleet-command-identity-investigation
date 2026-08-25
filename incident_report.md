\# Incident Report: FC-1701 Fleet Command Account Compromise



\## Executive Summary



A Microsoft Sentinel investigation identified a simulated account takeover affecting `captain.reyes@fleetcommand.lab`.



Analysis of 12 synthetic sign-in events found failed authentication activity followed by four successful high-risk sign-ins from an unknown Linux device. The account accessed Microsoft 365, Azure Portal, and Exchange Online from suspicious source locations. Two seven-minute location transitions provided additional impossible-travel evidence.



Based on the combined authentication failures, successful high-risk access, unmanaged device usage, unfamiliar source IP addresses, and impossible-travel activity, this incident is classified as a confirmed simulated account compromise.



\## Incident Details



\* Incident ID: FC-1701

\* Project: Fleet Command Identity Compromise Investigation

\* Environment: Microsoft Sentinel and Log Analytics

\* Evidence source: `FC1701\_SigninEvidence` watchlist

\* Account: `captain.reyes@fleetcommand.lab`

\* Data type: Synthetic identity telemetry

\* Events analyzed: 12

\* Investigation date: August 25, 2026

\* Severity: Critical

\* Status: Investigated — containment recommended



\## Scope



This investigation used a synthetic CSV dataset created specifically for defensive security training. The accounts, locations, and events do not represent a real person or production environment. The IP addresses use documentation-only ranges.



\## Evidence Summary



Microsoft Sentinel classified the 12 events as:



| Severity | Events |

| -------- | -----: |

| Critical |      4 |

| High     |      1 |

| Medium   |      3 |

| Low      |      4 |



The investigation identified:



\* Four successful high-risk sign-ins

\* Authentication failures preceding successful access

\* Access from an unknown Linux device

\* Source IP `203.0.113.77` associated with `Romulus-Relay-7`

\* Source IP `198.51.100.88` associated with `Neutral-Zone-Proxy`

\* Successful access to Microsoft 365

\* Successful access to Azure Portal

\* Successful access to Exchange Online

\* Two impossible-travel transitions occurring seven minutes apart

\* A final transition back to the legitimate `Earth-Hartford` location



\## Timeline Analysis



\### Authentication Attempts



The account experienced multiple failed sign-in and MFA events before successful access was recorded. This sequence is consistent with an attacker attempting to obtain or validate access to the account.



\### Successful High-Risk Access



Four successful high-risk sign-ins originated from an unknown Linux device:



1\. Microsoft 365 access from `Romulus-Relay-7`

2\. Azure Portal access from `Romulus-Relay-7`

3\. Exchange Online access from `Romulus-Relay-7`

4\. Azure Portal access from `Neutral-Zone-Proxy`



The successful Azure Portal events indicate potential access to administrative cloud resources. Exchange Online access raises the possibility of email collection, impersonation, or persistence through mailbox configuration.



\### Impossible Travel



KQL analysis identified two suspicious location transitions:



1\. `Romulus-Relay-7` to `Neutral-Zone-Proxy` in seven minutes

2\. `Neutral-Zone-Proxy` to `Earth-Hartford` in seven minutes



These transitions are not physically plausible and indicate that the same account was used from unrelated network locations within an unusually short period.



\## Indicators of Compromise



| Indicator                        | Type        | Significance                             |

| -------------------------------- | ----------- | ---------------------------------------- |

| `203.0.113.77`                   | Source IP   | High-risk access from Romulus-Relay-7    |

| `198.51.100.88`                  | Source IP   | High-risk access from Neutral-Zone-Proxy |

| `Unknown-Linux`                  | Device      | Unrecognized and unmanaged endpoint      |

| `captain.reyes@fleetcommand.lab` | Account     | Targeted identity                        |

| Microsoft 365                    | Application | Successful high-risk cloud access        |

| Azure Portal                     | Application | Potential administrative access          |

| Exchange Online                  | Application | Potential email exposure                 |



\## MITRE ATT\&CK Mapping



\* T1078 — Valid Accounts

\* T1078.004 — Cloud Accounts

\* T1110 — Brute Force

\* T1110.001 — Password Guessing



These mappings describe behaviors observed in the synthetic evidence and do not establish the attacker’s exact tooling or method.



\## Risk Assessment



The incident presents a critical identity-security risk because the suspicious user successfully accessed multiple cloud services. Possible effects include:



\* Unauthorized email access

\* Exposure of sensitive cloud information

\* Account impersonation

\* Malicious mailbox-rule creation

\* Changes to Azure resources or permissions

\* Additional authentication-method registration

\* Lateral movement into connected services



\## Recommended Containment Actions



1\. Disable the affected account temporarily.

2\. Revoke all active sessions and refresh tokens.

3\. Reset the account password using a known-safe administrative device.

4\. Review and remove unauthorized MFA methods.

5\. Require MFA re-registration.

6\. Block the suspicious source IP addresses where appropriate.

7\. Review Azure role assignments and recent administrative changes.

8\. Review Exchange Online mailbox rules, forwarding settings, and delegated access.

9\. Examine Microsoft 365 audit activity associated with the account.

10\. Restore access only after the account and trusted device are validated.



\## Recommended Security Improvements



\* Enforce phishing-resistant MFA for privileged accounts.

\* Require compliant or managed devices through Conditional Access.

\* Block legacy authentication.

\* Create alerts for high-risk successful sign-ins.

\* Detect impossible-travel activity.

\* Monitor sign-ins from new countries, IP addresses, and unmanaged devices.

\* Apply least-privilege access to Azure roles.

\* Maintain documented identity-incident response procedures.



\## Evidence Collected



\* `fc1701\_signin\_evidence.csv`

\* `investigation\_queries.kql`

\* `severity-summary.png`

\* `impossible-travel-evidence.png`

\* `high-risk-successful-signins.png`

\* Microsoft Sentinel watchlist alias: `FC1701\_SigninEvidence`



\## Conclusion



The evidence supports a confirmed simulated compromise of the Fleet Command account. Failed authentication activity was followed by successful high-risk access to Microsoft 365, Azure Portal, and Exchange Online from an unknown Linux device and suspicious network locations. Impossible-travel analysis further demonstrated that the activity was inconsistent with legitimate user behavior.



Immediate session revocation, credential reset, MFA review, cloud audit analysis, and validation of the trusted user and device would be appropriate containment actions in a production environment.



