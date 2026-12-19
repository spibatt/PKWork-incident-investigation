# Investigation timeline

The sources in this lab do not share a clock:

| Source | Event-time column | Date it shows |
| --- | --- | --- |
| CrowdStrike | `FirstBehavior` / ISO timestamp in `Behaviors` | 2026-02-06 |
| Palo Alto firewall | `StartTime` | 2026-10-02 |
| AWS CloudTrail | `SessionCreationDate` | 2026-10-02 |
| GCP audit logs | `Timestamp` | 2026-10-02 |
| Okta, email gateway, SecurityEvent | none (only `TimeGenerated`, the ingestion time) | — |

The order is reliable **within** each source. **Across** sources, it is built from logical dependencies, for example "the file must arrive before it runs" or "the backdoor account must exist before it signs in".

## Email (no event time)
1. Wave 1 via 198.51.100[.]42: `report.exe` to mirage (delivered) and psharma (held by the sandbox); a credential-phishing link to mirage; a macro-enabled `.docm` to admin@ (quarantined).
2. Wave 2 via 185.220.101[.]55 from `pkwork-hr-portal[.]xyz`: lures to mirage and psharma (delivered).
3. Lures to the CEO and jliu via 91.219.236[.]100 and 185.220.101[.]55. They share the lookalike domain `sh4repoint-pkwork[.]xyz` with the main campaign, so the same actor is likely.

## Endpoints (CrowdStrike clock, 2026-02-06 UTC)
| Time | Host | Event |
| --- | --- | --- |
| 14:46:27 | win11a | `report.exe` runs from mirage's Downloads folder |
| 14:50:15 | win11a | Run key `UpdateSvc` → `Temp\svchost_update.exe` |
| 14:51:42 | win11a | First LSASS dump attempt (`comsvcs.dll MiniDump`) |
| 15:18:42 | win11a | `report.exe --connect`: C2 connection |
| 17:44 → 18:33 | srv-file01, it-ws01, srv-dc01 | jliu: LSASS dumps, `report.exe`, shadow copies deleted on both servers, admin-share connections |
| 17:52 → 18:37 | win11c, dev-ws01 | spatel and aturner: `report.exe`, encoded PowerShell, Defender tampering, shadow copies deleted |
| 17:54 → 18:27 | win11a | Three attempts to disable Defender (two were wrongly closed as false_positive) |
| ~18:01 → 18:40 | win11a | Word documents staged to `C:\Temp\staging` |
| 18:02 → 18:31 | win11b, win11d | ceo and psharma: staging, `report.exe`, admin shares, Defender tampering |
| ~18:20 | win11a | `vssadmin delete shadows /all /quiet` |
| unknown | win11a | Security log cleared (EventID 1102) |

## Network and cloud (firewall/cloud clock, 2026-10-02 UTC)
| Time | Source | Event |
| --- | --- | --- |
| 10:41:00 → 10:42:36 | Firewall | win11a sweeps 25 ports on 10.0.1.200, all denied |
| 10:48:30, 10:49:15 | Firewall | win11a contacts 198.51.100[.]42 (small HTTPS exchanges) |
| 10:51:59 | Firewall | First connection to C2 192.0.2[.]100; spyware alert C2.Beacon.DNS at 10:52:12 |
| 11:00:12 | AWS | mirage console session (no MFA) begins: all 23 actions |
| 11:06:55 | Firewall | **182,986,352 bytes** sent to 192.0.2[.]100 over HTTPS |
| 11:30:15, 11:35:00 | AWS | backdoor-svc signs in from two IPs |
| 12:00:05 → 12:12:00 | GCP | Owner service account, open firewall, crypto-miner VMs, files read, log sinks deleted |

## Identity (Okta, no event time)
Password-only login as mirage from 198.51.100[.]42 → super admin granted → "Backdoor API Token" created → MFA deactivated or reset on psharma, ceo and mirage.
