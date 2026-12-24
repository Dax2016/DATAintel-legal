# DATAintel Security & Incident Response Policy

**Draft v0.1 | 24 December 2026 | Internal control validation required**

## 1. Scope and governance
Applies to production web/mobile apps, APIs, data stores, cloud infrastructure, CI/CD, personnel and approved providers. A designated Security Owner must maintain asset inventory, risk register, access reviews, control evidence, vulnerability remediation and incident coordination. Owner/contact: **[ASSIGN]**.

## 2. Security principles
Least privilege; tenant isolation; strong authentication; encryption in transit and appropriate encryption at rest; secrets management; data minimisation; controlled retention; audit logging; vulnerability management; secure development; tested backups and recovery; supplier due diligence; separation of production and non-production. These are policy requirements, not claims that every control is already implemented. Record evidence and status for each.

## 3. Identity and access
Access must be individually attributable, approved for business need, reviewed periodically and revoked promptly. Restrict privileged access. Never log secrets or place credentials in public client bundles. Native refresh tokens must use platform-protected secure storage; access tokens should remain in memory where practicable.

## 4. Customer data
Classify information as public, internal, confidential or restricted. Access Customer Data only for authorised service purposes. Support access must be approved, logged and limited. Do not use production customer data in development without an approved lawful and secured process.

## 5. Secure engineering
Changes require appropriate review, tests, dependency and secret scanning, configuration review and deployment approval. Triage vulnerabilities by severity and document remediation. Record emergency changes and post-deployment review.

## 6. Incident response
An incident includes suspected or confirmed unauthorised access, disclosure, alteration, loss, destruction, service compromise, credential exposure, malware, tenant-isolation failure or exfiltration.

1. Report and triage: record time, reporter, systems, data and severity.
2. Contain: revoke credentials, isolate systems, block malicious access and preserve evidence.
3. Investigate: establish scope, timeline, data subjects, categories and root cause.
4. Notify: assess legal, contractual and regulatory duties and notify within applicable timelines.
5. Eradicate and recover: remediate, restore from trusted backups and monitor.
6. Review: record lessons, owners, due dates and evidence.

Do not destroy evidence or make unsupported public statements. Coordinate communications through the incident lead and privacy/legal lead.

## 7. Privacy breach assessment
The Information Officer/privacy lead assesses applicable notification duties, including POPIA section 22 where applicable. Customer contracts may require earlier notice. Distinguish confirmed facts from unverified indicators.

## 8. Continuity and suppliers
Maintain recovery objectives, backup scope, restoration procedures, dependency inventory and communication plans. Test restoration. Review suppliers for security, privacy, access, location, incident notice, retention, deletion and subcontracting terms.

## 9. Evidence and review
Maintain access reviews, change records, vulnerability reports, incident logs, backup test evidence, supplier reviews, training and risk acceptances. Review annually and after material incidents or architecture changes.

Security contact: **[EMAIL]** | Policy owner: **[ROLE]**  
**Version:** 0.1 — Draft, not a certification or assurance