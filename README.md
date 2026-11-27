<h1 align="center">KQL Hunting Library</h1>
<p align="center"><b>Threat hunting queries for Microsoft Defender XDR and Microsoft Sentinel, mapped to MITRE ATT&CK.</b><br>Each query says what it finds, where it gets noisy and how to tune it.</p>

<p align="center">
  <img src="https://img.shields.io/badge/queries-18-2EE6A8?style=for-the-badge">
  <img src="https://img.shields.io/badge/Defender%20XDR-Advanced%20Hunting-0078D4?style=for-the-badge&logo=microsoft&logoColor=white">
  <img src="https://img.shields.io/badge/Microsoft%20Sentinel-Log%20Analytics-22A6F2?style=for-the-badge&logo=microsoftazure&logoColor=white">
  <img src="https://img.shields.io/badge/MITRE-ATT%26CK-E4405F?style=for-the-badge">
</p>

---

## How to use

1. Open **Advanced Hunting** in the Defender portal (endpoint and email queries) or **Logs** in Sentinel (identity and cloud queries).
2. Paste a `.kql` file, adjust the lookback and the tuning variables at the top, and run it.
3. Read the `Tuning` line in the header before turning a hunt into a detection rule.

Every file starts with the same header:

```kql
// <name>
// MITRE ATT&CK : technique IDs
// Data source  : product and tables
// What it finds: one-line description
// Tuning       : where it gets noisy and what to exclude
```

> **Defender vs Sentinel time column.** Defender XDR tables use `Timestamp`. The same tables streamed into Sentinel use `TimeGenerated`. Swap the column name if you run an endpoint or email query in Sentinel.

## Hunts

### 🖥️ Endpoint

| Hunt | ATT&CK | Tables |
|---|---|---|
| [Shadow copy and backup deletion](endpoint/backup_and_recovery_deletion.kql) | [`T1490`](https://attack.mitre.org/techniques/T1490/) | DeviceProcessEvents |
| [Microsoft Defender tampering and exclusions](endpoint/defender_tampering.kql) | [`T1562.001`](https://attack.mitre.org/techniques/T1562/001/) | DeviceProcessEvents, DeviceRegistryEvents |
| [Encoded PowerShell command lines](endpoint/encoded_powershell.kql) | [`T1059.001`](https://attack.mitre.org/techniques/T1059/001/) [`T1027`](https://attack.mitre.org/techniques/T1027/) | DeviceProcessEvents |
| [Living-off-the-land binaries downloading files](endpoint/lolbin_downloads.kql) | [`T1105`](https://attack.mitre.org/techniques/T1105/) [`T1218`](https://attack.mitre.org/techniques/T1218/) | DeviceProcessEvents |
| [LSASS memory dumping via command line](endpoint/lsass_dumping.kql) | [`T1003.001`](https://attack.mitre.org/techniques/T1003/001/) | DeviceProcessEvents |
| [Office apps spawning script hosts or shells](endpoint/office_spawning_shells.kql) | [`T1566.001`](https://attack.mitre.org/techniques/T1566/001/) [`T1204.002`](https://attack.mitre.org/techniques/T1204/002/) | DeviceProcessEvents |
| [Rare binaries in user-writable paths talking to the internet](endpoint/rare_binaries_beaconing.kql) | [`T1071`](https://attack.mitre.org/techniques/T1071/) [`T1105`](https://attack.mitre.org/techniques/T1105/) | DeviceNetworkEvents |
| [Remote monitoring and management (RMM) tools](endpoint/remote_access_tools.kql) | [`T1219`](https://attack.mitre.org/techniques/T1219/) | DeviceProcessEvents |
| [Scheduled tasks running from user-writable paths](endpoint/suspicious_scheduled_tasks.kql) | [`T1053.005`](https://attack.mitre.org/techniques/T1053/005/) | DeviceProcessEvents |

### 🪪 Identity

| Hunt | ATT&CK | Tables |
|---|---|---|
| [MFA fatigue (push bombing)](identity/mfa_fatigue.kql) | [`T1621`](https://attack.mitre.org/techniques/T1621/) | SigninLogs |
| [Successful sign-in from a country new for that user](identity/new_country_signin.kql) | [`T1078.004`](https://attack.mitre.org/techniques/T1078/004/) | SigninLogs |
| [OAuth app consent grants](identity/oauth_consent_grants.kql) | [`T1528`](https://attack.mitre.org/techniques/T1528/) | AuditLogs |
| [Password spray from a single IP](identity/password_spray.kql) | [`T1110.003`](https://attack.mitre.org/techniques/T1110/003/) | SigninLogs |
| [Privileged Entra ID role assigned](identity/privileged_role_assignment.kql) | [`T1098.003`](https://attack.mitre.org/techniques/T1098/003/) | AuditLogs |

### 📧 Email

| Hunt | ATT&CK | Tables |
|---|---|---|
| [Users who clicked a phishing link before it was removed](email/clicked_before_zap.kql) | [`T1566.002`](https://attack.mitre.org/techniques/T1566/002/) [`T1204.001`](https://attack.mitre.org/techniques/T1204/001/) | UrlClickEvents, EmailPostDeliveryEvents, EmailEvents |
| [Inbound mail from lookalike domains](email/lookalike_sender_domains.kql) | [`T1566`](https://attack.mitre.org/techniques/T1566/) [`T1583.001`](https://attack.mitre.org/techniques/T1583/001/) | EmailEvents |
| [Inbox rules that hide or forward mail](email/malicious_inbox_rules.kql) | [`T1564.008`](https://attack.mitre.org/techniques/T1564/008/) [`T1114.003`](https://attack.mitre.org/techniques/T1114/003/) | OfficeActivity (Exchange) |

### ☁️ Cloud apps

| Hunt | ATT&CK | Tables |
|---|---|---|
| [Mass file download from SharePoint or OneDrive](cloud/mass_file_download.kql) | [`T1530`](https://attack.mitre.org/techniques/T1530/) [`T1567`](https://attack.mitre.org/techniques/T1567/) | OfficeActivity |

## Pair it with

- [**iocx**](https://github.com/pulkit99dev/iocx): turns a threat report into IOC hunting queries for the same tables.
- [**mailtrace**](https://github.com/pulkit99dev/mailtrace): triages a phishing email and prints the KQL to find every other recipient.

## Notes

These queries are written against Microsoft's documented schemas for Defender XDR advanced hunting and Sentinel. Schemas and result codes change, and every tenant is different, so test each one in your environment and tune it before you alert on it. Pull requests with fixes and new hunts are welcome.

## License

MIT
