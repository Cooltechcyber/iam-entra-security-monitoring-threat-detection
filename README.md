# Project 7 — Microsoft Entra ID Security Monitoring & Threat Detection

Hands-on IAM security monitoring lab using **Microsoft Entra ID**, **Azure Log Analytics**, and **Kusto Query Language (KQL)**.

## Executive summary
This project demonstrates investigation of authentication failures, audit events, privileged role changes, Conditional Access decisions, and MFA evidence. It also establishes a pipeline from Entra diagnostic settings into Azure Log Analytics and tests KQL-based identity monitoring.

**Lab scope:** Authorized test identities only. Findings are based on observed events; an unsuccessful login or a detection threshold alone does not prove an attack.

## Architecture
Microsoft Entra ID (SignInLogs and AuditLogs) → Entra diagnostic settings → Azure Log Analytics workspace → KQL investigations.

- Workspace: `law-iam-security-monitoring`
- Resource group: `RG-IAM-Security-Monitoring`
- Diagnostic setting: `IAM-Security-Monitoring-Diagnostics`
- Enabled categories: `SignInLogs`, `AuditLogs`

## Investigations and results
| Area | Observed result | Interpretation |
|---|---|---|
| Failed authentication | Azure Portal failure with error 50126 | Invalid credentials; not proof of malicious activity |
| Repeated failures | Six failures for one test identity on Nov 12; later successful sign-in from same reported location | Worth investigation; location alone does not establish same device/person |
| Audit logs | User updates and group membership events examined | Audit trail for identity changes |
| Privileged role activity | PIM (`ms-pim`) added and removed Reports Reader for a test identity | Role lifecycle events recorded; expiration cause not independently established |
| Conditional Access | MFA policy not applied to an out-of-scope user; succeeded for in-scope user | Policy scoping and successful evaluation demonstrated |
| MFA | Requirement previously satisfied / satisfied by token claim | No evidence of a new MFA prompt during those sign-ins |
| Risk data | Sign-in risk fields unavailable in inspected view | Risk level not determined |
| Log Analytics | Both `SigninLogs` and `AuditLogs` returned records | Diagnostic forwarding and ingestion verified |
| Controlled user change | `Update user`, success, `UserManagement`, Nov 30 2026 17:47 UTC | KQL detected a real test account change |
| Repeated failure detection | Five-or-more failures in 24h query returned no matches | Query tested; no qualifying records in available data |

## KQL queries
See [queries/](queries/) for reusable examples:
- [Sign-in overview](queries/01-sign-in-overview.kql)
- [Failed sign-ins](queries/02-failed-sign-ins.kql)
- [Successful sign-ins](queries/03-successful-sign-ins.kql)
- [Audit events](queries/04-audit-events.kql)
- [Identity administration changes](queries/05-identity-changes.kql)
- [Repeated failed sign-ins](queries/06-repeated-failures.kql)

## Screenshot evidence

The following links reference the lab's numbered evidence files. Each image should be reviewed for sensitive identifiers before public sharing.

### Authentication and sign-in investigation

- [entra sign in logs](screenshots/01-entra-sign-in-logs.png) — Evidence 01
- [failed sign in events](screenshots/02-failed-sign-in-events.png) — Evidence 02
- [failed sign in investigation](screenshots/03-failed-sign-in-investigation.png) — Evidence 03

### Audit logs and identity changes

- [entra identity audit logs](screenshots/04-entra-identity-audit-logs.png) — Evidence 04
- [group membership modified properties](screenshots/05-group-membership-modified-properties.png) — Evidence 05
- [user account modification audit](screenshots/06-user-account-modification-audit.png) — Evidence 06
- [user authentication modified properties](screenshots/07-user-authentication-modified-properties.png) — Evidence 07

### Privileged Identity Management

- [privileged role assignment audit](screenshots/08-privileged-role-assignment-audit.png) — Evidence 08
- [privileged role assignment details](screenshots/09-privileged-role-assignment-details.png) — Evidence 09
- [privileged role removal audit](screenshots/10-privileged-role-removal-audit.png) — Evidence 10
- [privileged role removal details](screenshots/11-privileged-role-removal-details.png) — Evidence 11

### Conditional Access and MFA

- [conditional access sign in analysis](screenshots/12-conditional-access-sign-in-analysis.png) — Evidence 12
- [conditional access mfa success](screenshots/13-conditional-access-mfa-success.png) — Evidence 13
- [mfa authentication details](screenshots/14-mfa-authentication-details.png) — Evidence 14
- [sign in security analysis](screenshots/15-sign-in-security-analysis.png) — Evidence 15

### Authentication pattern analysis

- [failed sign in pattern analysis](screenshots/16-failed-sign-in-pattern-analysis.png) — Evidence 16
- [repeated authentication failures](screenshots/17-repeated-authentication-failures.png) — Evidence 17
- [successful sign in after failures](screenshots/18-successful-sign-in-after-failures.png) — Evidence 18
- [authentication location comparison](screenshots/19-authentication-location-comparison.png) — Evidence 19

### Log Analytics and KQL

- [log analytics workspace created](screenshots/20-log-analytics-workspace-created.png) — Evidence 20
- [kql sign in log query](screenshots/21-kql-sign-in-log-query.png) — Evidence 21
- [kql failed sign in analysis](screenshots/22-kql-failed-sign-in-analysis.png) — Evidence 22
- [kql successful sign in analysis](screenshots/23-kql-successful-sign-in-analysis.png) — Evidence 23
- [kql identity audit log analysis](screenshots/24-kql-identity-audit-log-analysis.png) — Evidence 24
- [kql identity change monitoring](screenshots/25-kql-identity-change-monitoring.png) — Evidence 25
- [kql user modification detection](screenshots/26-kql-user-modification-detection.png) — Evidence 26
- [kql administrative change monitoring](screenshots/27-kql-administrative-change-monitoring.png) — Evidence 27
- [kql repeated failed sign in detection](screenshots/28-kql-repeated-failed-sign-in-detection.png) — Evidence 28


## Security case study
Read [docs/security-case-study.md](docs/security-case-study.md) for investigation narrative, findings, limitations, and validation.

## Limitations and considerations
- Diagnostic settings do not ordinarily backfill historical Entra sign-in events.
- A successful Conditional Access MFA result can reflect an existing valid MFA claim.
- Same reported city is not proof of the same originating device or person.
- Detection queries are investigation aids, not definitive attack classifications.
- Log Analytics ingestion and retention may incur Azure charges.
