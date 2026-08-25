\# Incident FC-1701: Fleet Command Identity Compromise



\## Case Summary



Fleet Command security operations detected suspicious authentication activity involving the account captain.reyes@fleetcommand.lab.



The account normally signs in from Earth-Hartford using a managed Windows 11 device. During the incident window, repeated failed sign-ins originated from Romulus-Relay-7 using an unknown unmanaged Linux device. The failed attempts were followed by a rejected MFA challenge and then a successful authentication.



After gaining access, the suspicious device successfully reached Microsoft 365, the Azure Portal, and Exchange Online. A second unfamiliar address later accessed the Azure Portal through Neutral-Zone-Proxy. The legitimate managed device then signed in from Earth-Hartford shortly afterward, creating an impossible-travel indicator.



\## Investigation Objectives



1\. Establish the normal sign-in baseline for the Fleet Commander.

2\. Identify failed authentication and MFA activity.

3\. Locate the first suspicious successful sign-in.

4\. Trace applications accessed after the suspected takeover.

5\. Compare managed and unmanaged devices.

6\. Identify impossible-travel and IP-switching behavior.

7\. Determine the likely incident severity.

8\. Recommend containment and recovery actions.



\## Evidence Source



The investigation uses a controlled synthetic CSV dataset uploaded to Microsoft Sentinel.



File:



fc1701\_signin\_evidence.csv



Watchlist alias:



FC1701\_SigninEvidence



Search key:



EventId



All IP addresses use documentation-only ranges. No real credentials, personal sign-in records, or production systems are included.



\## Initial Indicators



\- Target account: captain.reyes@fleetcommand.lab

\- Normal source: 192.0.2.25

\- Suspicious source: 203.0.113.77

\- Secondary suspicious source: 198.51.100.88

\- Normal location: Earth-Hartford

\- Suspicious locations: Romulus-Relay-7 and Neutral-Zone-Proxy

\- Suspicious device: Unknown-Linux

\- Risk level: High

\- Conditional Access: Not applied

\- MFA activity: Rejected challenge followed by successful access



\## Initial Hypothesis



The evidence is consistent with an account takeover following repeated password attempts and MFA-related activity. The successful login from an unmanaged device was followed by access to cloud administration and email services.



The event should be treated as a high-severity identity compromise until investigation and containment are complete.



\## Planned Containment



\- Revoke active sessions and refresh tokens.

\- Reset the affected account password.

\- Require MFA re-registration.

\- Review authentication methods for unauthorized changes.

\- Block the suspicious IP addresses.

\- Review Azure and Exchange activity after the compromise.

\- Enforce Conditional Access for unmanaged devices.

\- Preserve the evidence and document the investigation timeline.



\## Lab Status



\- Azure subscription: Active

\- Cost budget: Configured

\- Log Analytics workspace: Deployed

\- Microsoft Sentinel: Enabled

\- Defender workspace connection: Connected

\- Synthetic evidence: Created

\- Watchlist upload: Pending Defender portal provisioning

