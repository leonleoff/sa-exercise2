# AI Usage Statement

In accordance with Exercise Sheet 1 (Task 1) and Exercise Sheet 2 (Tasks 1 and 11), this document records our planned and actual use of AI tools, the purpose of each use, and how we verified the output.

## 1. Planned AI Usage (Exercise Sheet 2, Task 1)

### 1.1 Basis for the plan

We based the plan on the literature review by Schmid et al. (2025), *Software Architecture Meets LLMs: A Systematic Literature Review* (arXiv:2505.16697), which we read for Sheet 1, Task 3. We took three points from it for our plan:

1. LLMs are useful assistants for well-structured tasks whose result can be checked against a source (classifying, structuring, formulating, checking consistency).
2. LLM output can be wrong or invented, so every result needs human review; the team stays responsible for decisions.
3. Open questions about real user needs cannot be answered by an LLM; they need real stakeholders (Task 9).

From this we derived the rule: **AI drafts and checks, the team decides and verifies.** Tasks that depend on real stakeholders (validation) use AI only for structuring anonymised results.

### 1.2 Plan per task

| Task | AI Usage | Model (plan) | Rationale |
| :--- | :--- | :--- | :--- |
| 2 – Stakeholder Analysis | Partial | GPT-5.4 | Brainstorm stakeholders and conflicts; the team rates importance and influence. |
| 3 – Requirements Sources | Partial | DeepSeek V4 Pro | Find candidate sources, standards and laws; every source is checked by the team. |
| 4 – Domain Model | Yes | Claude Opus 4.7 | Propose concepts, attributes and relationships; the team fixes the terminology. |
| 5 – Goal Model | Yes | GPT-5.4 | Derive goals and refinements from the PIBA; the team checks the logic of AND/OR refinements. |
| 6 – Use Case Model | Yes | Claude Opus 4.7 | Draft UML use cases and flows; the team checks them against the FRs. |
| 7 – Functional Requirements | Yes | GPT-5.4 | Formulate verifiable requirements from goals and use cases. |
| 8 – Non-Functional Requirements | Partial | GPT-5.4 | Find quality attributes and acceptance criteria; the team decides which characteristics matter. |
| 9 – Verification and Validation | Partial | Claude Opus 4.7 | Independent review for inconsistencies; validation itself is done with real stakeholders. |
| 10 – Artifact Synchronization | Yes | GPT-5.4 | Consistency checks across artifacts. |
| 11 – Organize Deliverables | Yes | DeepSeek V4 Pro | Formatting and documentation. |

Alternatively, with a stretched budget, GPT 6.2 Astra and Claude Fable 5.2 could be used.

### 1.3 Responsible use principles

- AI is used as an assistant. All generated content is reviewed by the team, and every requirement can be explained by the team.
- No personal data is sent to AI providers. Survey answers were anonymised before any AI processing (no names, IDs, timestamps or per-person rows; free text paraphrased).
- Statements taken from external sources are checked against the source itself, not against the AI's summary.

---

## 2. Actual AI Usage & Verification Log

| Deliverable / Activity | Tool(s) & model(s) used | Purpose | How the output was verified |
| :--- | :--- | :--- | :--- |
| PIBA (`exercise-1-piba.pdf`) | ChatGPT, Claude | Brainstorming and rephrasing the project description | Team review before submission |
| First drafts of `stakeholders/`, `sources/`, `models/`, `use-cases/`, `requirements/` (Tasks 2–8) | AI assistance as planned in section 1.2, used by the author of each artifact | Drafting tables, requirements and model elements | Review by the team: check marks and comments on the drafts, link check of all sources (2026-11-27), later checks VC-01 – VC-07 in the V&V report |
| Sorting the drafts into the Sheet 2 folder structure, file conversion (`.docx` → `.md`) | Antigravity (AI coding assistant) | Moving files, converting formats | Team compared the converted files with the originals |
| Draft of a consolidated specification | Google Gemini | Generate a complete IEEE 830 draft from our artifacts | Compared section by section with our artifacts (VC-07). The draft contradicted team decisions and contained false claims (e.g. "audited by a grader", "0 dangling references"); it was **not** submitted. Only checked parts were reused as structure (UC6 specification, ISO/IEC 25010 table, stakeholder descriptions). |
| Synchronization after the team decisions E1 – E14: editing the Markdown files, redrawing the domain, goal and use case diagrams in draw.io, trace script, consolidated PDF | Claude Code (Anthropic, Claude Opus 5.5) | Apply the decisions the team took in calls and chats to all files; find inconsistencies; build the PDF | Decisions were taken by the team before the files were changed; every change was reviewed in the Git diff by the team before submission; traces were checked with a script (traceability matrix, section 1.3). |
| Survey evaluation in the V&V report | Claude Code (Anthropic, Claude Opus 5.5) | Turn the anonymised survey summary into the results table and the list of consequences | Numbers checked against the anonymised summary; only anonymised data was used. |

**What AI did not do:** AI proposed options and recommendations for some decisions (E5 – E12), but the team took all decisions (E1 – E14). AI did not rate the stakeholders and did not answer the survey. Requirements that AI proposed but the team could not justify were removed or withdrawn (e.g. URL import `FR-03`, timing feedback `FR-45`).
