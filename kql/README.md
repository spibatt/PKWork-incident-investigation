# KQL queries

Run in Microsoft Defender XDR **Advanced hunting** (or Sentinel Logs) against the lab workspace.

1. Save [`functions/CSView.kql`](functions/CSView.kql) first, using **Save as function** with the name `CSView`. Most endpoint queries call it.
2. Each file states the question it answers, what it found and its evidence ID (E1–E13) in the report.
3. Table names (`OktaV2_CL`, `SEG_MailGuard_CL`, `MailGuard365_Threats_CL`, …) are specific to this lab's connectors. Adjust them for another environment.

| Folder | Data source | Queries |
| --- | --- | --- |
| `endpoint/` | CrowdStrikeDetections, SecurityEvent, SecurityAlert | event time, patient-zero chain, persistence, log clearing, scope, account hops, correlation gap |
| `network/` | CommonSecurityLog (Palo Alto) | C2 corroboration, exfiltration, internal port sweep |
| `email/` | Email gateway custom tables | phishing waves |
| `identity/` | OktaV2_CL | account takeover and persistence |
| `cloud/` | AWSCloudTrail, GCPAuditLogs | sessions, user-data decoding, defense evasion, GCP activity |
