Fleet Command: The Seven-Minute Crossing

«An original science-fiction learning narrative based on the FC-1701 Microsoft Sentinel investigation.»

Captain’s Log

Stardate 1701.25

Fleet Command received an automated warning concerning Captain Reyes’s cloud identity. Her credentials had been used repeatedly from Romulus-Relay-7—yet Reyes was physically stationed in Earth-Hartford.

At first, the security computer could not determine whether this was an attack, a malfunction, or ordinary travel.

Our mission was to reconstruct the incident, identify the intruder’s movements, and protect Fleet Command before the stolen identity could be used again.

---

Act I: Building the Sensor Array

“Computer,” Commander Ross ordered, “establish a new investigation sector.”

A protected Azure resource group appeared on the tactical display:

"rg-fc1701-sentinel-lab"

This resource group acted like a sealed mission compartment. Everything used during the investigation would be organized inside it.

Next, the crew activated a Log Analytics workspace:

"law-fc1701-bravoshift"

Lieutenant Ghostline explained its purpose.

«“The workspace is our evidence archive. Security records enter here so they can be searched, compared, and investigated.”»

But an evidence archive alone could not recognize an attack.

Fleet Command brought Microsoft Sentinel online.

The tactical display illuminated.

Sentinel was the ship’s security-analysis system—a cloud SIEM. It could collect security evidence, search it with KQL, identify suspicious patterns, and help an analyst reconstruct an incident.

A five-dollar Azure budget alert was also established. It would warn the crew about spending, although it would not physically stop the services.

The sensor array was operational.

---

Act II: The Twelve Signals

The investigation contained 12 synthetic sign-in events involving:

"captain.reyes@fleetcommand.lab"

Each event recorded information such as:

- Time
- Account
- Source IP address
- Location
- Application
- Authentication result
- Device
- Risk level
- Conditional Access status
- Event ID

The file was named:

"fc1701_signin_evidence.csv"

The Microsoft Defender portal refused to open the normal watchlist controls. The crew repeatedly arrived at the same settings screen.

Commander Ross frowned.

«“The navigation system is sending us in circles.”»

Ghostline examined an alternate route.

«“The graphical controls are malfunctioning, but the underlying Azure service remains available. We can communicate with it directly.”»

The crew launched Azure Cloud Shell in PowerShell mode. The CSV was uploaded into the temporary Cloud Shell session.

Using the Azure REST API, they transmitted the evidence directly into a Sentinel watchlist named:

"FC1701_SigninEvidence"

The computer responded:

Status Code: 201 — Created

At first, the watchlist reported:

Provisioning State: Uploading

Moments later:

Provisioning State: Succeeded

The evidence had entered Sentinel.

---

Act III: The KQL Investigation

Commander Ross opened the Log Analytics console.

“KQL mode,” he ordered.

KQL—Kusto Query Language—allowed the crew to ask precise questions about the security evidence.

Their first query was simple:

_GetWatchlist('FC1701_SigninEvidence')
| count

The computer returned:

12

All evidence records were present.

The crew then reconstructed the complete timeline by arranging the events according to their timestamps.

They searched for failed authentication attempts.

Several appeared before the suspicious successful sign-ins.

This sequence mattered. Failed attempts followed by successful access can indicate that someone was guessing credentials, testing a stolen password, or attempting to satisfy MFA.

Then the crew isolated successful high-risk sign-ins.

Four events appeared.

The stolen identity had successfully accessed:

- Microsoft 365
- Azure Portal
- Exchange Online
- Azure Portal again

Every high-risk event used an unknown Linux device.

The first suspicious source was:

"203.0.113.77 — Romulus-Relay-7"

The second was:

"198.51.100.88 — Neutral-Zone-Proxy"

These were fictional locations and documentation-only IP addresses, but they represented the type of evidence a real SOC analyst would examine.

“This is no longer just an attempted intrusion,” Ross said. “The account was successfully used.”

---

Act IV: The Seven-Minute Crossing

The crew activated the impossible-travel query.

The query placed successful sign-ins in chronological order. For each event, it used "prev()" to retrieve the previous time, IP address, and location.

It then used "datetime_diff()" to calculate the number of minutes between the two events.

The result appeared on the tactical display.

Transition One

Romulus-Relay-7 → Neutral-Zone-Proxy

Time between sign-ins:

Seven minutes

Transition Two

Neutral-Zone-Proxy → Earth-Hartford

Time between sign-ins:

Seven minutes

No person could physically travel between those locations in seven minutes.

The most likely explanation was that the same identity was being used from different network locations by different systems—or by an attacker using proxy infrastructure.

Impossible travel does not automatically prove an attack. VPNs, mobile networks, and inaccurate geolocation can produce false positives.

But this case contained additional evidence:

- Failed authentication activity
- Successful high-risk access
- Unknown Linux device
- Unfamiliar IP addresses
- Multiple cloud applications accessed
- Two rapid location changes

Together, those signals created a high-confidence compromise finding.

---

Act V: Tactical Classification

The crew classified all 12 events:

- Critical: 4
- High: 1
- Medium: 3
- Low: 4

The four critical events represented successful high-risk access.

The low-severity events helped establish Captain Reyes’s normal behavior. This was important: analysts need both suspicious and legitimate activity to understand what changed.

The case was mapped to MITRE ATT&CK:

- T1078 — Valid Accounts
- T1078.004 — Cloud Accounts
- T1110 — Brute Force
- T1110.001 — Password Guessing

MITRE ATT&CK gave the crew a standard vocabulary for describing the attacker’s behavior.

It did not prove exactly which tool the attacker used. It categorized what the evidence suggested had occurred.

---

Act VI: Containment

Commander Ross issued the recommended containment orders:

1. Temporarily disable Captain Reyes’s account.
2. Revoke all active sessions and refresh tokens.
3. Reset the password from a trusted administrative device.
4. Inspect registered MFA methods.
5. Remove unauthorized authentication methods.
6. Require MFA re-registration.
7. Review Azure role assignments and administrative changes.
8. Inspect Exchange Online forwarding settings and mailbox rules.
9. Audit Microsoft 365 activity.
10. Restore access only after validating the user and device.

The crew also recommended phishing-resistant MFA, managed-device requirements, Conditional Access policies, least privilege, and alerts for high-risk sign-ins and impossible travel.

---

Final Captain’s Log

The compromise was reconstructed from 12 synthetic identity events.

We did not merely upload a file and take screenshots.

We built an Azure security environment, deployed Microsoft Sentinel, bypassed a malfunctioning portal interface through the Azure REST API, ingested structured evidence, investigated it with KQL, identified an account-takeover pattern, mapped the behavior to MITRE ATT&CK, and produced a professional incident report.

Three pieces of visual evidence were preserved:

- Severity analysis
- Impossible-travel detection
- Successful high-risk sign-ins

The complete investigation was committed with Git and transmitted to the public Fleet Command archive—GitHub.

Incident FC-1701: investigated.

Evidence: preserved.

Account compromise: confirmed within the simulation.

Mission status: complete.
