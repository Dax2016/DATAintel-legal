# DATAintel Data Retention & Deletion Policy

**Draft v0.1 | 24 December 2026 | Retention schedule verification required**

## 1. Principles
Retain personal information and Customer Data only as long as necessary for defined purposes, subject to law, accounting, security, contract and dispute needs. Retention periods must be specific, configured, tested and reviewed. No unverified durations are invented in this draft.

## 2. Schedule to complete before publication

| Category | Purpose | Period | Owner / trigger |
|---|---|---|---|
| Account profile | Account management | [SET] | Account deletion |
| Auth/session records | Security | [SET] | Expiry/revocation |
| Datasets and versions | Service delivery | [CUSTOMER/PLAN] | Customer request/termination |
| Analysis jobs/results | Service delivery | [SET] | Customer request |
| AI consent records | Evidence | [SET] | Legal expiry |
| AI prompts/responses | AI feature | [VERIFY PROVIDER + SET] | Request/expiry |
| Billing records | Tax/accounting/disputes | [STATUTORY] | Legal expiry |
| Security logs | Security/abuse | [SET] | Expiry |
| Support records | Support/disputes | [SET] | Case closure |
| Backups | Recovery | [ROTATION] | Backup expiry |

## 3. Account deletion
Users must be able to request deletion in-app and through a public external web resource **[PUBLIC DELETION URL]**. Verify identity/authority without undue friction, explain consequences, allow appropriate export and provide a request reference. Deletion must not be replaced by account freezing.

The workflow must cover account/profile, authentication sessions, organisation memberships, user-owned content, files, dataset versions, analysis results, AI interaction data and relevant subprocessors, subject to lawful exceptions. Organisation-owned data must not be deleted merely because an individual user leaves; remove access and follow the organisation's instructions.

## 4. Exceptions
Limited data may be retained for tax/accounting, fraud prevention, security investigations, legal claims, litigation holds, regulatory duties, chargebacks or contract enforcement. Restrict access, use only for that purpose and delete when the basis ends. Explain exceptions to the requester.

## 5. Backups and subprocessors
Deletion from live systems may not immediately remove immutable/rotating backups. Protect backups from ordinary access, do not use them for normal processing, and expire them under a documented schedule. Reapply deletion/suppression records after restoration. Send deletion instructions to subprocessors and record completion where required. Verify provider retention and backup windows.

## 6. Export and payment subscriptions
Document export formats, scope and time window. Account deletion, app uninstall and subscription cancellation are separate. Google Play subscriptions must be cancelled in Google Play; payment providers may retain transaction records under legal duties.

## 7. Verification
Test deletion end-to-end across databases, object storage, replicas, logs, backups, AI providers and subprocessors. Maintain minimal evidence of request, systems processed, exceptions and completion without keeping unnecessary copies.

Owner: **[PRIVACY / DATA GOVERNANCE ROLE]**  
**Version:** 0.1 — Draft until schedule and deletion workflow are implemented and verified