# M365 & Exchange Online Operational Runbooks

Sanitized, production-style checklists, Standard Operating Procedures (SOPs), and troubleshooting templates for **Microsoft 365**, **Exchange Online / Hybrid Exchange**, **Active Directory / Microsoft Entra ID**, and **Email Security (Proofpoint)**.

These guides reflect practical day-to-day enterprise operations, ITIL-aligned incident handling, and least-privilege governance practices—stripped of all tenant-specific, proprietary, and confidential data.

> **Disclaimer:** All domains (`contoso.com`, `example.com`), ticket IDs, and identifiers are fictitious placeholders. Review, test in a non-production tenant, and align every procedure with your organization's security and change-management policies before use.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| [docs/mail-flow-and-message-trace-checklist.md](docs/mail-flow-and-message-trace-checklist.md) | End-to-end triage checklist for Exchange Online / Hybrid mail-flow issues using Message Trace (`Get-MessageTraceV2`), headers, connectors, DNS auth, and quarantine checks. |
| [docs/hybrid-user-provisioning-deprovisioning-sop.md](docs/hybrid-user-provisioning-deprovisioning-sop.md) | Joiner / Mover / Leaver (JML) SOP for AD attribute-based provisioning, Entra Connect sync validation, license assignment, mailbox conversion, and offboarding. |
| [docs/proofpoint-allow-block-review-process.md](docs/proofpoint-allow-block-review-process.md) | Governance workflow for spam/phishing analysis and Proofpoint allow/block rule changes, including a decision matrix and periodic cleanup checklist. |
| [templates/incident-escalation-template.md](templates/incident-escalation-template.md) | ITIL-friendly handoff template for escalating complex mail-flow, identity, or email-security incidents. |

---

## Core Operational Principles

- **Verify before changing:** Gather message traces, headers, and sync status before editing rules or attributes.
- **Least scope & reversibility:** Prefer sender-specific or auth-fix solutions over broad domain allowlists; record rollback steps and ticket references on every change.
- **Auditability:** Link every production change and exception to an approved ticket (`INC` / `REQ` / `CHG`) with an owner and review date.
- **SLA & communication:** Keep stakeholders updated during major incidents with clear impact, workaround, and next-update times.

---

## Author

**G D Udhayvinayak** — Microsoft 365 Lead | Cloud & Infrastructure Operations | Azure Certified (AZ-104) | ITIL Certified | Preparing for **SC-300**

## License

MIT License — see [LICENSE](LICENSE).
