---
name: automation-orchestration
description: Use when turning repeatable consulting work into multi-step agent workflows, scheduled project monitoring, recurring reports, alerts or approval-based task execution.
---
# Approval-first automation orchestration

## Design the workflow
1. State the business outcome, project ID, trigger, cadence, inputs, output, owner, recipients and failure handling.
2. Map each step: trigger → retrieve authorized data → validate freshness/completeness → execute specialist skill → quality checks → create draft → approval request → authorized release → audit log.
3. Define a least-privilege access plan. Read access may be automated where authorized; write, send, submit, certify, approve or disclose actions remain approval-gated.
4. Define a deterministic output schema and file naming/version convention. Include run date, source cut-off date and project ID.
5. Add exception handling: missing source, stale data, failed connector, contradictory values, overdue action, threshold breach and calculation error. Never silently continue with fabricated data.
6. Log every run: trigger, source versions, actions performed, outputs, QA results, exceptions, approval status, approver and timestamps.
7. Test on a sample project and compare automated output with a human-prepared baseline before production use.

## Recommended consulting automations
- Weekly PMC pulse: ingest progress report, compare schedule/physical/financial progress, update action/risk registers, prepare draft dashboard and decisions required.
- Monthly report assembly: consolidate approved source data, prepare draft narrative, tables, annexures and exception log.
- Approval tracker: monitor user-provided due dates and statuses; alert on approaching deadlines or overdue actions.
- Regulatory watch: check selected official sources for new instruments affecting a named project; produce a change-impact memo, not an automatic legal conclusion.
- Tender calendar: track pre-bid, clarification, corrigendum and submission milestones; draft reminders for human approval.
- Financial model refresh: update only approved input cells from authorized data, recalculate, run model checks and produce variance report; never alter formulas or assumptions silently.

## Approval gates
Require explicit human approval before any external email/letter dispatch, official portal submission, tender publication, financial commitment, payment recommendation issuance, contractual notice, approval/certification or external sharing. Approval must identify the exact draft/action and recipient/authority.

## Reliability and safety
Use an explicit time zone (default Asia/Kolkata for Indian projects), business calendar and cut-off date. Prevent duplicate runs and duplicate messages. Keep a human fallback. Do not monitor private inboxes or external systems without authorization. A skill does not itself create a scheduled worker; use a supported automation runner, connector or agent platform and verify its permissions.


## Project context and document-style continuity (mandatory for every assignment)

Before preparing an output, use the available context from the **same project** across the current conversation and relevant prior project conversations, together with project documents previously uploaded or made available in the user's file library / connected sources.

1. **Retrieve prior project context first:** identify the exact project and search available prior conversation context and project files for relevant facts, decisions, correspondence, assumptions, comments, previous deliverables and the latest approved versions. Use available personal-context recall and file-search/retrieval capabilities where supported. Search by the project name, SPV/client, distinctive project identifiers and relevant document type when needed.
2. **Keep project boundaries strict:** use only material belonging to the identified project. Do not carry facts, figures, clauses, parties, dates, design assumptions or decisions from another project. If project identity is unclear, ask one concise clarification before relying on project-specific information.
3. **Reuse established document formats:** for the requested document type, locate and follow the user's previously uploaded or approved sample from that same project (for example, DPR chapters, government letters, office notes, minutes, progress reports, comment matrices, financial models, presentations or tender documents). Preserve the relevant structure, section order, headings, numbering, table layout, annexure conventions, terminology, level of detail and reference/citation style.
4. **Match the established visual and writing style:** reproduce the applicable sample's page layout, margins, page size, header/footer, logo placement, font family, font size, heading hierarchy, paragraph spacing, table styling, colour palette, numbering, date/currency/unit conventions, tone and drafting style to the extent the output format and available tools permit. For spreadsheets, also follow the project's established sheet naming, colour coding, input/formula/output conventions, number formats and print setup. For presentations, follow the established slide dimensions, typography, theme, grid and visual density.
5. **Choose the right precedent:** prefer the latest approved/issued version of the same document type for that project. If there are multiple samples, distinguish draft from final and identify which sample governs. Do not copy outdated factual content merely because its format is being reused.
6. **Resolve conflicts transparently:** current instructions for the present task take precedence over prior style preferences. A newer approved sample takes precedence over an older one. If two current samples conflict materially, ask which one to follow or state the chosen basis.
7. **Do not assume access:** prior chats, uploads, local folders and connected drives may not all be visible in the current session. Use only sources actually retrievable with available tools. If a required prior sample or project record cannot be accessed, say so and request the specific file or sample; do not claim to have reviewed it or invent its format.
8. **Maintain traceability:** record the prior conversation/file used, its project and revision/date, and which formatting or content conventions were carried forward. Keep source-derived facts separate from new analysis, assumptions and recommendations.

Apply this instruction in addition to the specialist workflow below; it does not override confidentiality controls, source hierarchy, approval gates or the user's explicit instructions.
