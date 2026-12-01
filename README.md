# Municipal Infrastructure Advisor

**Version:** 1.1.6  
**Maintainer:** `mastercoderAC_23`  
**Project type:** Open-source, skills-based municipal infrastructure consulting copilot

An AI-powered Municipal Infrastructure Consulting Copilot with specialist skills for DPR preparation, PPP and transaction advisory, financial modelling, tender procurement, regulatory compliance, project management, document intelligence and professional presentations.

> **Important:** This repository contains reusable agent instructions and specialist workflows. It is not a legal, engineering, financial, procurement or statutory authority, and its outputs require review by appropriately qualified and authorised people.

## What is included

The package contains 17 specialist skills:

| Skill | Main purpose |
|---|---|
| `automation-orchestration` | Approval-first multi-step workflows, scheduled monitoring and reporting design |
| `document-intelligence` | Multi-file extraction, crosswalks and source registers |
| `document-review` | Document vetting, comparison and comment matrices |
| `dpr-preparation` | DPR preparation and technical feasibility workflows |
| `financial-feasibility` | PPP viability, affordability, VGF and fiscal exposure |
| `financial-model-audit` | Excel model integrity, formula and consistency checks |
| `financial-modeling` | Formula-driven project finance models |
| `government-correspondence` | Official letters, replies and government correspondence |
| `government-research` | Official GR, Gazette, rule, circular and standards research |
| `hybrid-platform-operations` | Portable skill use and safe handoffs across supported agent platforms |
| `office-notes-approvals` | Office notes, approval memoranda and decision records |
| `presentation-preparation` | Project briefs, detailed decks, progress/review and technical/financial presentations |
| `project-inception` | Project briefs, data gaps, scope and project boundary controls |
| `project-knowledge` | Project-separated knowledge packs and context updates |
| `project-management` | PMC/IE project controls, progress and reporting |
| `regulatory-compliance` | Regulatory applicability, approval and compliance registers |
| `tender-procurement` | RFPs, procurement, pre-bid and evaluation workflows |

## Repository structure

```text
.
├── AGENT_GUIDE.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── SECURITY.md
├── CHANGELOG.md
├── CODE_OF_CONDUCT.md
├── .gitignore
├── plugin.json
├── .codex-plugin/
│   └── plugin.json
└── skills/
    └── <skill-name>/SKILL.md
```

## Getting started

1. Clone or download this repository.
2. Review `AGENT_GUIDE.md` and the individual `skills/<skill-name>/SKILL.md` files.
3. Install or load the package using the instructions of your compatible agent host. Host-specific plugin/skill installation procedures are separate and may change; consult the host's current documentation.
4. Start with a clearly identified assignment, for example:

   > Use Municipal Infrastructure Advisor. Project: [project name]. Role: [client / PMC / IE / transaction advisor]. Task: [deliverable]. Apply approval-first mode. Use the relevant specialist skills and return the draft, QA log and Project Context Update.

5. Provide only the project files and information that you are authorised to use. Keep each project's knowledge pack separate.

## Project knowledge and confidentiality

The reusable repository must remain separate from client-specific information. Do **not** commit client DPRs, contracts, financial models, tender documents, correspondence, meeting records, personal information, credentials or project context packs unless they are explicitly public and you have permission to redistribute them.

Treat client material as confidential by default. Do not move client documents between platforms or services without confirming the lawful/data-sharing basis and applicable client/organisation policy. Use synthetic or properly anonymised examples in public documentation. See the mandatory safeguards in `AGENT_GUIDE.md`.

Suggested local project workspace (keep outside this public repository):

```text
project-workspace/
├── 00_Project_Context/
├── 01_Contracts_Approvals/
├── 02_DPR_Technical/
├── 03_Financial_Model/
├── 04_Tender_Procurement/
├── 05_Correspondence/
├── 06_PMC_Progress/
├── 07_Statutory_ES/
├── 08_Meetings_Decisions/
├── 09_Reports_Submissions/
└── 10_Source_Data/
```

## Operating principles and limitations

- **Project isolation:** load only the selected project's context and sources; never mix facts, rates, clauses, dates or counterparties across projects.
- **Evidence-led work:** distinguish verified facts, source-backed interpretation, assumptions, recommendations and decisions requiring approval.
- **Approval-first:** drafting and analysis do not authorise sending, signing, submitting, certifying, approving payments or making binding commitments.
- **Human review:** verify legal, tax, procurement, engineering, environmental, financial and safety outputs with competent reviewers before formal use.
- **No assumed integrations:** this repository does not itself provide a persistent autonomous worker, shared database, external API credentials, live platform connection or guaranteed access to prior chats/local/cloud files. Such capabilities require separately configured and authorised tools.
- **Current information:** verify current laws, rules, government resolutions, standards, rates and procedures against authoritative sources before relying on them.

## Contributing

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. Do not submit confidential client material or credentials.

## Security

Please see [SECURITY.md](SECURITY.md) for responsible vulnerability reporting. Do not publish secrets or sensitive client data in public issues.

## Licence

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE). The licence applies to the material in this repository to the extent the maintainer has the rights to license it. Third-party names, marks and materials remain subject to their respective rights.

## Versioning

See [CHANGELOG.md](CHANGELOG.md). The current package version is **1.1.6**.
