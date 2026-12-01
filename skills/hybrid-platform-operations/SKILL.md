---
name: hybrid-platform-operations
description: Use when deploying or using the municipal consulting skill set across ChatGPT and Claude, transferring project context safely, or designing a platform-neutral workflow.
---
# Hybrid ChatGPT and Claude operations

## Platform roles
- ChatGPT: use the Municipal Infrastructure Advisor plugin, connected file tools and available spreadsheet/document workflows where authorized.
- Claude: use the portable `skills/*/SKILL.md` files as Claude Skills where supported by the user's Claude plan/workspace. Configure Claude separately; plugin installation in ChatGPT does not install skills in Claude.
- External automation: use an approved workflow runner and connectors for schedules, triggers, project data and notifications. This package does not provision an API, server, Claude connector or cloud database.

## Portable skill deployment
1. Copy the selected skill directory, including its `SKILL.md`, into the Claude Skills/custom skills interface supported by the user's account.
2. Preserve YAML frontmatter name and description. Keep any supporting references adjacent to the skill if later added.
3. Test with a non-confidential sample project and compare output to the ChatGPT version.
4. Maintain a single version-controlled master copy of each skill. When changing a skill, update the master and redeploy to both platforms.

## Safe cross-platform handoff
Use a project handoff bundle containing: project ID; latest context update; controlling document register; approved baseline facts; assumptions; open issues; task instruction; output template; confidentiality classification. Include only files needed for the task.

## Data governance
Do not transfer confidential government/client documents to another platform unless contract, employer policy and client instructions allow it. Remove personal data not needed for the task. Do not paste API keys, credentials or privileged access tokens into skill files or prompts.

## Output parity
Use the same evidence hierarchy, project boundary, citation format, approval gates and output templates on both platforms. Check formulas and references independently; do not assume one model's generated workbook or legal research is correct because another platform produced it.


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
