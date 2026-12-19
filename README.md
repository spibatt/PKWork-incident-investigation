# PKWork: multi-stage incident investigation (Microsoft Sentinel / Defender XDR)

> **Training lab.** PKWork is a fictional company in a simulated SOC training environment. All accounts, hosts, IP addresses and domains are simulated. No real organisation or person is involved.

An end-to-end investigation of a simulated intrusion. It began with phishing and spread across endpoints, Okta, AWS and GCP. The work was done in Microsoft Defender XDR **Advanced hunting** over a Microsoft Sentinel workspace. The investigation produced a full incident report: timeline, scope, IOCs, MITRE ATT&CK mapping and response plan.

📄 **[Read the incident report (PDF)](report/PKWork-incident-report.pdf)**

## The attack in one picture

```
Phishing (report.exe)
   └─► win11a: execution → Run-key persistence → LSASS dump → Defender tampering
          ├─► C2 to 192.0.2[.]100 (HTTP/DNS)  →  ~183 MB exfiltrated over HTTPS
          ├─► Lateral movement: 5 more accounts, 7 more hosts incl. file server and DC
          │      └─► Shadow copies deleted (ransomware staging, no encryption observed)
          └─► Same password reused in the cloud (no MFA)
                 ├─► Okta:  super admin, "Backdoor API Token", MFA reset on other users
                 ├─► AWS:   backdoor IAM admin, S3 data read, CloudTrail stopped and deleted,
                 │          security group opened, 5× GPU instances running a remote script
                 └─► GCP:   Owner service account, firewall opened, crypto-miner VMs,
                            confidential files read, log sinks deleted
```

## Key findings

| Area | Finding |
| --- | --- |
| Initial access | Lookalike-domain phishing that failed SPF/DKIM/DMARC was still delivered |
| Endpoint | Masqueraded persistence (`svchost_update.exe` in a Run key), LSASS dumping, Security log cleared (EventID 1102) |
| Exfiltration | One allowed HTTPS transfer of 182,986,352 bytes to the C2 server, corroborated by endpoint and firewall |
| Spread | Six accounts on eight hosts; five accounts start within 23 minutes of the first |
| Identity & cloud | One reused password without MFA gave access to Okta, AWS and GCP. Each got backdoor accounts and had its logging disabled |
| Detection | Two Defender-tampering detections were closed as `false_positive` but were true positives. A separate incident held related activity: a **correlation** gap, not a detection gap |

## Analysis highlights

- **Event time is not ingestion time.** `TimeGenerated` showed a single reload time for every row. Endpoint, firewall and cloud sources each ran on their own clock, and some had no event time at all. So the timeline was built per source and linked across sources by logical dependency ("data must be staged before it is sent"), not by sorting one column.
- **Absence of evidence is not evidence of absence.** The attacker cleared or disabled logging on the endpoint, in AWS and in GCP. Each "no results" was checked against log tampering and coverage gaps before it was used as a conclusion.
- **Vendor labels were checked against the evidence.** CrowdStrike labelled shadow-copy deletion as T1486 (Data Encrypted for Impact). The behaviour is T1490 (Inhibit System Recovery), and no encryption was observed.
- **A reusable KQL function.** [`CSView`](kql/functions/CSView.kql) de-duplicates CrowdStrike detections, unpacks nested JSON fields and orders by event time. Every endpoint query builds on it.

## Repository layout

```
report/            Final incident report (PDF)
kql/functions/     CSView: saved function used by the endpoint queries
kql/endpoint/      CrowdStrike and Windows Security event hunting
kql/network/       Palo Alto firewall (CommonSecurityLog): C2, exfiltration, scanning
kql/email/         Email gateway: phishing waves
kql/identity/      Okta: account takeover and persistence
kql/cloud/         AWS CloudTrail and GCP audit logs
docs/              ATT&CK mapping and investigation timeline
```

Every query file starts with a comment that states the question it answers and the evidence ID (E1–E13) it supports in the report.

## MITRE ATT&CK coverage

12 tactics and 28 techniques, from T1566 Phishing to T1496 Resource Hijacking. See [docs/attack-mapping.md](docs/attack-mapping.md).

## Tools and skills

Microsoft Sentinel · Microsoft Defender XDR Advanced hunting · KQL · CrowdStrike Falcon data · Palo Alto firewall logs · Okta · AWS CloudTrail · GCP Cloud Audit Logs · MITRE ATT&CK · incident timeline reconstruction · incident reporting

## Notes

- IOCs are defanged (`192.0.2[.]100`) in documentation. They are left plain inside queries, so the queries still run.
- Screenshots have tenant identifiers redacted.
- Completed as part of the Cybersecurity Bootcamp at CyberSteps. The scenario and lab environment belong to the course provider.

**Author:** Frederico Azevedo · [LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE)
