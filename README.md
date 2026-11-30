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

## Evidence
Screenshots 01–28 were captured during the lab and will be uploaded to [screenshots/](screenshots/). Screenshots are not yet published in this repository. Redact account identifiers, IP addresses, session IDs, tenant IDs, and authentication device metadata before publishing.

## Security case study
Read [docs/security-case-study.md](docs/security-case-study.md) for investigation narrative, findings, limitations, and validation.

## Limitations and considerations
- Diagnostic settings do not ordinarily backfill historical Entra sign-in events.
- A successful Conditional Access MFA result can reflect an existing valid MFA claim.
- Same reported city is not proof of the same originating device or person.
- Detection queries are investigation aids, not definitive attack classifications.
- Log Analytics ingestion and retention may incur Azure charges.
