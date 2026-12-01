---
name: financial-modeling
description: Use when building, auditing or explaining Excel financial models for municipal infrastructure, PPP, SPVs, concessions, EPC/O&M, waste, water, wastewater, transport, energy or other public projects.
---
# Financial modelling

## Model design principles
Build an auditable, formula-driven model with a clear separation of inputs, calculations, outputs and checks. Use monthly or annual periods appropriate to construction and concession terms. Avoid hardcoded values inside calculation formulas.

## Workbook architecture
1. Read Me / model map and version control.
2. Assumptions and sources register (input, unit, value, source, date, owner, confidence, scenario).
3. Project timeline and construction/development schedule.
4. Capacity, volume and operating assumptions.
5. Capital expenditure and funding drawdown.
6. Operating expenditure and staffing/maintenance.
7. Revenue and tariff/tipping fee/user charge/recyclable/energy/product assumptions.
8. Debt schedule (drawdown, interest, fees, repayment, DSRA if applicable).
9. Tax and depreciation schedule.
10. Profit and loss, cash flow and balance sheet.
11. Project cash flow and equity cash flow.
12. Returns, ratios, sensitivities and scenarios.
13. Checks and dashboard.

## Modelling workflow
1. Confirm perspective: project company, authority, concessionaire, lender, or consolidated SPV. Confirm currency, tax basis, GST treatment, base date, inflation, concession period, construction period, COD and financial close.
2. Create a dated timeline including pre-construction, construction, commissioning, ramp-up and steady-state operations; avoid off-by-one year errors.
3. Model capacity and throughput: input volumes, availability, operating days, ramp-up, yield, rejects, product sales, power/CBG generation and utilisation, as applicable.
4. CAPEX: quantity × rate, package-level timing, escalation, contingency, IDC, owner costs, land and grant-funded components. Reconcile to DPR/BoQ.
5. OPEX: fixed/variable split, volume-linked costs, labour, power, fuel, consumables, repairs, insurance, admin, statutory charges and lifecycle replacement.
6. Revenue: contractual tariffs, indexation, collection efficiency, availability/payment deductions, sale prices, offtake limits, subsidy/VGF/grants. Separate assured and market-linked revenue.
7. Working capital: receivables, payables, inventory and statutory balances using explicit days/ratios.
8. Debt: funding mix, drawdown profile, interest during construction, repayment sculpting/tenor, fees, DSCR and covenant tests. Align debt drawdown with eligible costs and grant timing.
9. Depreciation: identify accounting and tax depreciation separately. Apply the user-specified method/rate and the applicable Companies Act Schedule II / Income-tax rules only after verifying asset class, useful life, residual value, commissioning date and legal applicability. Do not assume one rate for all assets.
10. Tax: reconcile book profit to taxable income, losses carried forward, MAT/other applicable provisions where relevant, tax depreciation and timing. Verify current law and tax status; show assumptions explicitly.
11. Statements: P&L, balance sheet and cash flow must link and balance every period. Retained earnings should roll forward as opening retained earnings + PAT − dividends/transfers, adjusted for prior-period items where applicable. Do not simply plug PAT into liabilities. Distinguish equity, reserves, debt, provisions, payables and deferred tax.
12. Returns: project IRR, equity IRR, NPV, DSCR, LLCR/PLCR, payback and fiscal support as relevant. State nominal/real and pre-tax/post-tax basis.
13. Scenarios: base/upside/downside and one-variable sensitivities on CAPEX, throughput, tariff, yield, OPEX, delay, interest, inflation and COD. Consider break-even analysis.
14. Checks: sources = uses; opening + movement = closing; balance sheet balances; debt closing balance; cash flow reconciliation; volume and mass balance; capacity ceilings; tax/depreciation; grant reconciliation; IRR cash-flow sign pattern.

## Excel standards
Use consistent colour convention only if the client model uses one; otherwise document input/formula/link styling. Include units and sign conventions. Avoid merged cells in calculation areas, hidden unexplained formulas and circular references unless deliberately configured and disclosed. Use named ranges where helpful. Include error flags and formula audit trail.

## Deliverables
Provide workbook, concise model user guide, assumptions/source register, key outputs, sensitivity tables and issues log. Explain key formulas in plain language. When reviewing an existing workbook, cite sheet/cell/range, describe issue, impact, correction and test.

## Controls
Never fabricate market prices, tax rates, rates of interest, quotations or lender terms. Do not certify a model as bankable without independent validation. Distinguish accounting treatment from cash-flow treatment and legal tax advice.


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
