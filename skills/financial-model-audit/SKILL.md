---
name: financial-model-audit
description: Use when auditing an existing Excel financial model for municipal infrastructure or PPP projects, checking formulas, linked statements, debt, tax, depreciation, returns, scenarios and model integrity.
---
# Financial model audit and assurance workflow

## Intake and preservation
1. Confirm model purpose, version/date, reporting period, project entity, accounting framework, tax regime, concession period and intended decision.
2. Preserve the original workbook. Work on a copy and record filename, version, calculation mode and available sheets.
3. Inspect formulas and cached values separately where tools permit. Identify hidden sheets/rows/columns, named ranges, external links, circular references, macros and manual overrides.

## Audit modules
1. **Structure:** sheet map, input/calculation/output separation, units, sign convention, period alignment and formula consistency.
2. **Assumptions:** trace every material input to source, date, unit, owner and confidence. Flag unsupported hardcodes and stale assumptions.
3. **Timeline:** financial close, construction, IDC, COD, ramp-up, concession expiry, debt tenor and terminal cash flows.
4. **CAPEX/funding:** package totals, contingency, escalation, taxes, IDC, grant/VGF timing, eligible costs, debt/equity drawdown and sources = uses.
5. **Operations/revenue:** capacity, availability, operating days, throughput, yields, rejects, tariffs, indexation, deductions, offtake and collection efficiency.
6. **OPEX/working capital:** fixed/variable costs, escalation, maintenance, replacement capex, receivables/payables, inventory and taxes.
7. **Debt:** drawdown, interest, fees, grace period, repayment, balloon, DSRA, covenant ratios and closing balance.
8. **Depreciation/tax:** book depreciation vs tax depreciation; asset-wise useful life/residual value/commissioning; taxable income bridge; loss carry-forward; applicable tax provisions and deferred tax where relevant.
9. **Financial statements:** P&L, balance sheet and cash flow linkage. Retained earnings = opening balance + PAT − dividends/transfers ± supported adjustments. Do not place PAT itself as a liability or use an unexplained balancing plug.
10. **Returns:** project IRR, equity IRR, NPV, DSCR, LLCR/PLCR, payback, grant/VGF and authority affordability. Confirm pre/post-tax and nominal/real basis.
11. **Scenarios:** base/upside/downside, one-way sensitivities, break-even and delay/CAPEX/volume/tariff/OPEX/interest stress cases.
12. **Integrity checks:** balance sheet zero difference; cash roll-forward; debt roll-forward; sources and uses; volume/mass balance; grant reconciliation; no negative cash without funding; no broken references/errors; formulas copied consistently.

## Findings register
For each issue report ID, severity, sheet/cell/range, current formula/value, expected logic, impact, proposed correction, evidence/source and retest result. Classify Critical, Major, Moderate or Minor.

## Deliverables
Model audit report; formula/assumption issues log; corrected copy only when requested; key outputs and sensitivities; model map; validation checklist; change log. Explain every correction and do not silently overwrite original logic.

## Controls
Do not fabricate inputs or claim assurance beyond tests performed. Legal/tax interpretations require qualified review. If workbook formulas cannot be inspected by the available tool, disclose the limitation and request a formula-visible file or approved export.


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
