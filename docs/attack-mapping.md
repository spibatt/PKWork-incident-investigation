# MITRE ATT&CK mapping

Evidence IDs (E1–E13) refer to section 4 of the [incident report](../report/PKWork-incident-report.pdf) and to the matching query files in [`kql/`](../kql).

| Tactic | Technique | Evidence |
| --- | --- | --- |
| Initial Access | T1566.001 Spearphishing Attachment · T1566.002 Spearphishing Link | E2 |
| Execution | T1204.002 Malicious File · T1059.001 PowerShell · T1059.004 Unix Shell | E3, E11 |
| Persistence | T1547.001 Registry Run Keys · T1136.003 Create Cloud Account · T1098.001 Additional Cloud Credentials · T1098.003 Additional Cloud Roles | E4, E9, E10, E12 |
| Privilege Escalation | T1078.004 Valid Accounts: Cloud Accounts | E9, E10 |
| Defense Evasion | T1036.005 Match Legitimate Name or Location · T1070.001 Clear Windows Event Logs · T1562.001 Disable or Modify Tools · T1562.007 Disable or Modify Cloud Firewall · T1562.008 Disable or Modify Cloud Logs · T1027 Obfuscated Files or Information | E3–E5, E10, E12 |
| Credential Access | T1003.001 LSASS Memory | E3 |
| Discovery | T1046 Network Service Discovery | [port sweep](../kql/network/03-internal-port-sweep.kql) |
| Lateral Movement | T1021.002 SMB/Windows Admin Shares | E8 |
| Collection | T1005 Data from Local System · T1074.001 Local Data Staging · T1530 Data from Cloud Storage | E3, E10, E12 |
| Command and Control | T1071.001 Web Protocols · T1071.004 DNS · T1105 Ingress Tool Transfer | E6, E11 |
| Exfiltration | T1041 Exfiltration Over C2 Channel | E7 |
| Impact | T1490 Inhibit System Recovery · T1496 Resource Hijacking (hypothesis) | E3, E10, E12 |

## Notes on the mapping

- **T1490, not T1486.** CrowdStrike labelled `vssadmin delete shadows /all /quiet` as T1486 *Data Encrypted for Impact*. Deleting shadow copies prevents recovery. It is the classic step *before* ransomware encryption, but it is not encryption, and no encryption was observed. The correct mapping is T1490.
- **T1496 is a hypothesis.** Eight GPU instances (five AWS p3.16xlarge, two GCP VMs named `crypto-miner-*`) running a remote script strongly suggest mining. No mining traffic was captured, because logging had been disabled.
- **T1078.004 as privilege escalation.** No exploit was used. The attacker gained admin through valid cloud credentials (one reused password, no MFA) and then granted themselves higher roles.
