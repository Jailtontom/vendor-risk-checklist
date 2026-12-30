# Vendor Risk Checklist and NIST CSF 2.0: how the questions relate to GV.SC

**Checklist version 1.5.1 · Mapping version 1.0, December 30, 2026 · Free to use and share with attribution (CC BY 4.0)**

The [Vendor Risk Checklist](https://github.com/Jailtontom/vendor-risk-checklist) is a free set of 42 plain-language questions that help community banks and credit unions choose, contract with, monitor and leave technology providers. This page shows which questions relate to **Cybersecurity Supply Chain Risk Management (GV.SC)**, a category of the Govern function in the [NIST Cybersecurity Framework 2.0](https://doi.org/10.6028/NIST.CSWP.29).

**How to read it.** "Direct" means the questions address the main point of the outcome. "Partial" means they help with part of it, and the last column says what is missing. Answering the questions does not by itself achieve an outcome.

| CSF 2.0 | Outcome | Questions | Match | What the questions ask, and what they leave out |
|---|---|---|---|---|
| GV.SC-01 | A cybersecurity supply chain risk management program, strategy, objectives, policies, and processes are established and agreed to by organizational stakeholders | 23, 25 | Partial | Risk appetite for outsourcing set by the board and senior management; review schedule and sign-off. They do not create a written program or policy. |
| GV.SC-02 | Cybersecurity roles and responsibilities for suppliers, customers, and partners are established, communicated, and coordinated internally and externally | 5, 18, 24 | Partial | Internal owner for each provider; the provider's duty to give notice of incidents. They do not cover all supplier, customer and partner roles. |
| GV.SC-03 | Cybersecurity supply chain risk management is integrated into cybersecurity and enterprise risk management, risk assessment, and improvement processes | 6, 23, 26 | Partial | Oversight in proportion to harm; issues tracked to closure; who may accept an open risk. They do not describe the wider risk program. |
| GV.SC-04 | Suppliers are known and prioritized by criticality | 1, 2, 4, 24 | Direct | Data and systems touched; effect of an outage; shared dependencies; one inventory with a risk level and the reason for it. |
| GV.SC-05 | Requirements to address cybersecurity risks in supply chains are established, prioritized, and integrated into contracts and other types of agreements with suppliers and other relevant third parties | 15–18, 21, 39 | Partial | Data ownership and use, exit terms, service levels, incident notice, audit rights, use of data to train AI. They do not list the security controls a contract should require. |
| GV.SC-06 | Planning and due diligence are performed to reduce risks before entering into formal supplier or other third-party relationships | 1–6, 8–13, 38, 40, 41 | Direct | Planning before signing; security reports and their scope; incident history; end-of-support components; financial condition; subcontractors; AI use, limits and testing. |
| GV.SC-07 | The risks posed by a supplier, their products and services, and other third parties are understood, recorded, prioritized, assessed, responded to, and monitored over the course of the relationship | 24–28, 30, 32, 42 | Direct | Inventory and periodic review; issue tracking; service levels and incident notices; security advisories; changes in subcontractors, ownership or AI models. |
| GV.SC-08 | Relevant suppliers and other third parties are included in incident planning, response, and recovery activities | 18, 28, 29, 37, 42 | Partial | Time to notify; root-cause reports; recovery tests; emergency exit; fallback if AI fails. They do not ask whether the provider joins the institution's incident exercises. |
| GV.SC-09 | Supply chain security practices are integrated into cybersecurity and enterprise risk management programs, and their performance is monitored throughout the technology product and service life cycle | 10, 27, 30, 32 | Partial | End-of-support components, performance and changes over time. They do not address secure development or component inventories (SBOM). |
| GV.SC-10 | Cybersecurity supply chain risk management plans include provisions for activities that occur after the conclusion of a partnership or service agreement | 16, 34–37 | Direct | Exit assistance and fees; tested data extract; transition plan; return or deletion of data; emergency exit. |

**Outside this mapping.** Seven questions cover other subjects: accessibility for customers with disabilities (7, 14, 22, 33), billing and pricing (19, 31), and integration with other providers (20).

**Limits.** This mapping is the author's own reading. NIST has not reviewed or endorsed it. The checklist is a free, non-binding operational aid. It is not legal advice and does not replace an institution's own risk assessment.

**Source of the outcomes:** NIST, *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, February 26, 2024.

Jailton de Andrade Raimundo · Corrections are welcome: open an issue in the repository.
