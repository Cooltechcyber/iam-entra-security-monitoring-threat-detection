# Security case study — IAM Monitoring & Threat Detection

## Objective
Demonstrate detection and investigation of authentication and identity administration events in a controlled Microsoft Entra ID lab, including central log collection and KQL analysis.

## Method
1. Reviewed Entra interactive sign-in failures, status codes, authentication details, locations, and subsequent successful sign-ins.
2. Examined audit events for group membership changes, user authentication method updates, and PIM-managed role assignments/removals.
3. Compared Conditional Access results for in-scope and out-of-scope test users; inspected MFA authentication details.
4. Deployed Azure Log Analytics workspace `law-iam-security-monitoring` and forwarded `SignInLogs` and `AuditLogs` using Entra diagnostic settings.
5. Ran KQL queries for sign-in summaries, failed authentication, audit events, user changes, and repeated failures.
6. Changed a dedicated lab user's job title and detected the resulting successful `Update user` event in `AuditLogs`.

## Findings
**F01 — Invalid credentials:** An Azure Portal sign-in failed with error 50126. This indicates unsuccessful authentication, not necessarily malicious access.

**F02 — Clustered failures:** Six failures for a test account on Nov 12 were followed by a successful sign-in from the same reported geographic location. Without corroborating device/IP/user context, attribution remains uncertain.

**F03 — Authentication method change:** An audit record initiated by Azure MFA StrongAuthenticationService showed authentication-app-related modified properties. The record alone does not establish unauthorized activity.

**F04 — Privileged role lifecycle:** `ms-pim` recorded successful addition and removal of the Reports Reader role for a lab account. The events do not independently prove that removal was triggered by time expiration.

**F05 — Conditional Access scope:** A lab MFA policy was not applied to an out-of-scope sign-in, and returned Success for an in-scope sign-in. Authentication details showed MFA had previously been satisfied.

**F06 — Centralized audit detection:** The workspace ingested both sign-in and audit records. A controlled job-title modification generated a successful `Update user` / `UserManagement` event detected via KQL at 2026-11-30 17:47 UTC.

**F07 — Detection query without matches:** The five-failures-in-24-hours query returned no matches in the available ingested data. This is not evidence that no failures occurred elsewhere or before diagnostic forwarding began.

## Analyst conclusions
The lab demonstrates working collection, query execution, and event-level investigation. Future improvements include alert rules, tuned thresholds, IP/device correlation, retention/cost controls, and documented response playbooks.

## Evidence handling
Use redacted screenshots only. Avoid publishing unredacted email addresses, tenant/object IDs, IP addresses, session IDs, token identifiers, or authentication device metadata.
