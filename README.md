\# Fleet Command Identity Compromise Investigation



A hands-on Microsoft Sentinel investigation of a simulated cloud-account takeover.



This project follows Incident \*\*FC-1701\*\*, in which a Fleet Command account experiences failed authentication attempts, successful high-risk cloud access, and impossible-travel activity. Synthetic identity telemetry was uploaded to Microsoft Sentinel, investigated with KQL, and documented through an incident-response report.
Learn Through the Story

Prefer learning through narrative?

Read "The Seven-Minute Crossing" (episode-the-seven-minute-crossing.md), an original science-fiction retelling that explains the complete Sentinel investigation as a Fleet Command mission.



\## Project Highlights



\* Deployed a Microsoft Sentinel lab in Azure

\* Created and connected a Log Analytics workspace

\* Ingested 12 synthetic identity events through a Sentinel watchlist

\* Used KQL to reconstruct the sign-in timeline

\* Identified four successful high-risk sign-ins

\* Detected two impossible-travel transitions

\* Profiled suspicious source IP addresses and locations

\* Classified events by severity

\* Documented containment and remediation recommendations

\* Preserved sanitized screenshots for portfolio evidence



\## Investigation Summary



The investigation identified suspicious authentication activity involving:



\* Account: `captain.reyes@fleetcommand.lab`

\* Unknown Linux device

\* Source IP: `203.0.113.77`

\* Source IP: `198.51.100.88`

\* Locations: `Romulus-Relay-7` and `Neutral-Zone-Proxy`

\* Microsoft 365 access

\* Azure Portal access

\* Exchange Online access

\* Two location transitions occurring only seven minutes apart



The combined evidence supports a confirmed simulated account compromise.



\## Severity Summary



| Severity | Events |

| -------- | -----: |

| Critical |      4 |

| High     |      1 |

| Medium   |      3 |

| Low      |      4 |



\## Evidence



\### Severity Classification



!\[Sentinel severity summary](severity-summary.png)



\### Impossible-Travel Detection



!\[Impossible-travel evidence](impossible-travel-evidence.png)



\### Successful High-Risk Sign-ins



!\[Successful high-risk sign-ins](high-risk-successful-signins.png)



\## Investigation Workflow



1\. Created an Azure resource group and Log Analytics workspace.

2\. Enabled Microsoft Sentinel on the workspace.

3\. Connected the workspace to the Microsoft Defender portal.

4\. Created a synthetic CSV containing normal and malicious sign-in activity.

5\. Uploaded the evidence as a Sentinel watchlist using the Azure REST API.

6\. Confirmed successful ingestion with `\_GetWatchlist()`.

7\. Ran KQL queries to analyze failures, successful access, source IPs, applications, severity, and impossible travel.

8\. Recorded findings in a structured incident report.

9\. Developed containment and security-improvement recommendations.



\## Example KQL



\### Confirm Evidence Ingestion



```kusto

\_GetWatchlist('FC1701\_SigninEvidence')

| count

```



\### Successful High-Risk Sign-ins



```kusto

\_GetWatchlist('FC1701\_SigninEvidence')

| where ResultType == "0" and RiskLevel =\~ "high"

| project

&#x20;   Timestamp = todatetime(Timestamp),

&#x20;   Application,

&#x20;   Location,

&#x20;   IPAddress,

&#x20;   Device,

&#x20;   TrustType,

&#x20;   ConditionalAccessStatus

| sort by Timestamp asc

```



\### Impossible-Travel Detection



```kusto

\_GetWatchlist('FC1701\_SigninEvidence')

| where ResultType == "0"

| project

&#x20;   Timestamp = todatetime(Timestamp),

&#x20;   IPAddress,

&#x20;   Location,

&#x20;   Application

| sort by Timestamp asc

| serialize

| extend

&#x20;   PreviousTime = prev(Timestamp),

&#x20;   PreviousIP = prev(IPAddress),

&#x20;   PreviousLocation = prev(Location)

| extend MinutesSincePrevious = datetime\_diff("minute", Timestamp, PreviousTime)

| where Location != PreviousLocation

&#x20;   and MinutesSincePrevious between (0 .. 120)

| project

&#x20;   CurrentTime = Timestamp,

&#x20;   TravelPath = strcat(PreviousLocation, " -> ", Location),

&#x20;   Minutes = MinutesSincePrevious,

&#x20;   IPTransition = strcat(PreviousIP, " -> ", IPAddress),

&#x20;   Application

```



\## MITRE ATT\&CK Mapping



\* T1078 — Valid Accounts

\* T1078.004 — Cloud Accounts

\* T1110 — Brute Force

\* T1110.001 — Password Guessing



The mappings describe behavior represented by the synthetic evidence and do not claim knowledge of an attacker’s exact tooling.



\## Recommended Containment



\* Disable the affected account temporarily

\* Revoke active sessions and refresh tokens

\* Reset the password from a trusted administrative device

\* Review and remove unauthorized MFA methods

\* Require MFA re-registration

\* Review Azure role assignments

\* Inspect Exchange Online forwarding and mailbox rules

\* Audit Microsoft 365 activity

\* Block suspicious indicators where appropriate

\* Restore access only after validating the user and device



\## Repository Contents



| File                               | Purpose                                        |

| ---------------------------------- | ---------------------------------------------- |

| `fc1701\_signin\_evidence.csv`       | Synthetic sign-in evidence                     |

| `investigation\_queries.kql`        | Reusable Sentinel investigation queries        |

| `case\_brief.md`                    | Initial scenario and investigation objectives  |

| `incident\_report.md`               | Complete findings and response recommendations |

| `severity-summary.png`             | Severity-analysis evidence                     |

| `impossible-travel-evidence.png`   | Impossible-travel evidence                     |

| `high-risk-successful-signins.png` | Successful high-risk access evidence           |



\## Skills Demonstrated



\* Microsoft Sentinel

\* Azure Log Analytics

\* Kusto Query Language

\* Identity threat detection

\* Account-takeover investigation

\* Impossible-travel analysis

\* Indicator analysis

\* Incident triage

\* MITRE ATT\&CK mapping

\* Containment planning

\* Technical documentation

\* Azure REST API usage



\## Ethical and Privacy Notice



This project is an educational defensive-security lab. All accounts, events, locations, and devices are fictional. The dataset contains no production credentials or personal information. The IP addresses are reserved documentation ranges and are not attributed to real attackers.



\## Project Status



Investigation complete. Evidence validated in Microsoft Sentinel and documented for portfolio review.



