# DATAintel AI Transparency & Consent Notice

**Draft v0.1 | 24 December 2026 | Verify implementation before publication**

## 1. Purpose
DATAintel combines deterministic analytics with optional AI-assisted interpretation. Its principle is **Evidence before explanation**. AI helps explain analytical evidence; it does not replace the underlying analysis, human judgement or customer accountability.

## 2. What AI does
Depending on plan and feature, AI may explain statistical findings, summarise patterns, suggest interpretations, identify caveats and help communicate results. Output is probabilistic and may be inaccurate, incomplete, biased, outdated or fabricated. Verify material claims against source data and deterministic results.

## 3. Intended data flow
The current interpretation design requires a completed deterministic analysis and fresh affirmative consent under the current policy version. It sends the user's disclosure question and deterministic analysis summary to the configured external AI provider. It is designed not to send the original uploaded CSV in this interpretation flow. This must be continuously verified against code, production requests, logs, provider configuration and contracts. Do not extend this claim to other AI features without separate verification.

The internal AI data-flow register must identify exact fields, metadata, providers, models, locations, logging, retention and provider training settings.

## 4. Consent
Where required, the user must take a clear affirmative action before the external AI request. Consent must not be preselected or bundled with unrelated terms. The screen must describe the feature, data sent, purpose, external provider category, risks and Privacy Policy. Users should be able to decline and continue with non-AI features where available. Record account/user, policy version, feature and timestamp. Withdrawal stops future requests relying on that consent; it does not necessarily undo prior lawful processing or legally required records.

## 5. Providers and transfers
External providers are identified in the maintained Subprocessor & Transfer Register. Provider, model, processing location, retention and training settings can change and must be reviewed. Do not promise zero retention, no training or a specific country unless contractually and technically verified.

## 6. User responsibilities and prohibited reliance
Only submit data you are authorised to process. Minimise identifiers and sensitive fields. Do not submit confidential, special or regulated data unless expressly approved. AI output is not legal, medical, financial, tax, accounting, safety or other professional advice. Do not use it as the sole basis for employment, credit, insurance, healthcare, education access, housing, law enforcement or other high-impact decisions without a separate lawful assessment, safeguards and qualified human oversight.

## 7. Reporting and change control
Report materially inaccurate, unsafe, discriminatory or privacy-invasive output to **[AI GOVERNANCE / SUPPORT CONTACT]**. Material changes to data sent, purposes, provider, model, retention, training or consent require privacy/security review and updated notice; obtain fresh consent where required.

### Consent-screen implementation checklist
Clearly identify the AI feature; state what data is sent; state the external provider category; link the Privacy Policy; describe that output may be wrong; explain consent is optional where applicable; provide affirmative unselected control; record exact policy version; provide a way to withdraw future consent. Do not imply that consent to AI is acceptance of all unrelated terms.

**Contact:** [PRIVACY / AI GOVERNANCE EMAIL] | **Version:** 0.1 — Draft