# Security Policy

## Supported Versions

Only the latest release of Screenata receives security updates. We deploy
continuously from the `rc-prod` branch; older builds are not maintained.

| Version        | Supported          |
| -------------- | ------------------ |
| Latest (`rc-prod`) | :white_check_mark: |
| Older releases | :x:                |

## Reporting a Vulnerability

If you believe you have found a security vulnerability in Screenata, please
report it privately. **Do not open a public GitHub issue.**

- **Email:** security@screenata.com
- **GitHub:** use [private vulnerability reporting](https://github.com/wox-jing/demo-app/security/advisories/new)

Please include:

1. A description of the issue and its potential impact.
2. Steps to reproduce, including any proof-of-concept code.
3. Affected versions, environments, or configurations.
4. Your name and contact information for follow-up (optional).

## Response Process

- We acknowledge new security vulnerability reports within **2 business days**.
- We aim to provide an initial assessment within **5 business days**.
- Critical issues are patched and released as soon as a fix is verified;
  lower-severity issues are scheduled into the next regular release.
- Once a fix ships, we coordinate disclosure with the reporter and credit
  researchers who wish to be named.

## Scope

In scope:

- The Screenata web application, API, browser extension, and supporting
  infrastructure under the `wox-jing/demo-app` repository.

Out of scope:

- Findings that require physical access to a user's device.
- Social engineering of Screenata employees, customers, or vendors.
- Denial-of-service attacks or volumetric testing against production.
- Vulnerabilities in third-party dependencies that have no demonstrated
  impact on Screenata.

## Safe Harbor

We will not pursue legal action against researchers who:

- Make a good-faith effort to comply with this policy.
- Avoid privacy violations, data destruction, and service disruption.
- Give us reasonable time to remediate before public disclosure.

## Customer Support, Security & AI Feedback Channels

This page is publicly accessible to customers, users, and external interested parties via our website footer and Help Center (`https://screenata.com`).

### 1. General Customer Support & Problem Reporting
- **Channel:** Email [support@screenata.com](mailto:support@screenata.com) or use the in-product **Help & Support** widget.
- **Scope:** Product issues, service disruptions, account assistance, and general support requests.

### 2. Security Issues & Suspected Incident Reporting
- **Channel:** Email [security@screenata.com](mailto:security@screenata.com) (also published at `https://screenata.com/.well-known/security.txt`).
- **Scope:** Suspected security incidents, data privacy concerns, and vulnerability disclosures.

### 3. AI System Feedback, Complaints & Concerns (ISO 42001)
- **Channel:** Email [support@screenata.com](mailto:support@screenata.com) (subject prefix: `[AI Feedback]`) or submit via the in-product **Help & Support** widget.
- **Scope:** Users, customers, and other interested parties may report feedback, complaints, unintended behavior, bias, or safety concerns regarding our AI features. All AI-related submissions are logged and reviewed by our Compliance & Engineering team.

### 4. Response Expectations
- Support and feedback inquiries are triaged on a best-effort basis during business days (no fixed contractual first-response SLA is committed on this page unless specified in an enterprise agreement).
