# AI Usage Statement

In accordance with Exercise Sheet 1 (Task 1) and Exercise Sheet 2 (Tasks 1 and 11), this document records our planned and actual use of AI tools, the purpose of each use, and how we verified the output.

## 1. Planned AI Usage (Exercise Sheet 2, Task 1)

### 1.1 Basis for the plan

We based the plan on the literature review by Schmid et al. (2025), *Software Architecture Meets LLMs: A Systematic Literature Review* (arXiv:2505.16697), which we read for Sheet 1, Task 3. We took three points from it for our plan:

1. LLMs are useful assistants for well-structured tasks whose result can be checked against a source (classifying, structuring, formulating, checking consistency).
2. LLM output can be wrong or invented, so every result needs human review; the team stays responsible for decisions.
3. Open questions about real user needs cannot be answered by an LLM; they need real stakeholders (Task 9).

From this we derived the rule: **AI suggests and checks, the team decides and verifies.** Tasks that depend on real stakeholders (validation) use AI only for structuring anonymised results.

### 1.2 Plan per task

| Task | AI Usage | Model (plan) | Rationale |
| :--- | :--- | :--- | :--- |
| 2 – Stakeholder Analysis | Partial | GPT-6.2 Sol | Team brainstorms stakeholders and conflicts and rates importance and influence; the AI model digitizes the sketch. |
| 3 – Requirements Sources | Partial | DeepSeek V4.1 Flash | Find candidate sources, standards and laws; every source is checked by the team. |
| 4 – Domain Model | Partial | Claude Opus 5.5 | Team brainstorms concepts and relationships; the team builds the class model; the AI model fixes the terminology. |
| 5 – Goal Model | Partial | GPT-6.2 Sol | Team brainstorms goals from the PIBA; the team builds the model; the AI model refines and checks the AND/OR refinements. |
| 6 – Use Case Model | Partial | Claude Opus 5.5 | Team brainstorms use cases and alternative flows; the team writes them; the AI model checks them against the FRs. |
| 7 – Functional Requirements | Partial | GPT-6.2 Sol | Improve the wording so that each requirement is verifiable; the team derives the requirements from goals and use cases. |
| 8 – Non-Functional Requirements | Partial | GPT-6.2 Sol | Find quality attributes and acceptance criteria; the team decides which characteristics matter. |
| 9 – Verification and Validation | Partial | Claude Opus 5.5 | Independent review for inconsistencies; validation itself is done with real stakeholders. |
| 10 – Artifact Synchronization | Partial | Claude Opus 5.5 | Find inconsistencies and apply the team's decisions in all files; the team reviews every change. |
| 11 – Organize Deliverables | Yes | Claude Opus 5.5 | Formatting, layout and the consolidated PDF. |

### 1.3 Responsible use principles

- AI is used as an assistant. All generated content is reviewed by the team, and every requirement can be explained by the team.
- No personal data was sent to AI providers. The survey was anonymous and collected no names or contact details; before any AI-assisted step, IDs and timestamps were also removed. The deliverables report only counts and paraphrased free text.
- Statements taken from external sources are checked against the source itself, not against the AI's summary.

---

## 2. Actual AI Usage & Verification Log

The team took all decisions and is responsible for the content of every artifact. We used AI in three roles: as a **brainstorming partner**, to **improve our texts** and for **layout**. Every result was reviewed by the team before it went into a deliverable.

| Role | Tool(s) & model(s) used | What AI did | How we verified it |
| :--- | :--- | :--- | :--- |
| **Brainstorming** | AI tools as planned in section 1.2 (ChatGPT, Claude, DeepSeek) | Collected ideas and alternatives for the PIBA, stakeholders, candidate sources, goals, use cases and requirements, and possible ways to resolve the open points after the survey. | The team discussed the ideas and chose what to use; all decisions are recorded in the decision log (E1 – E14, traceability matrix). Ideas the team could not justify were dropped. |
| **Improving texts** | AI tools as planned in section 1.2; Claude Code (Anthropic, Claude Opus 5.5) for the final version | Improved the wording of all texts, made the terminology consistent and applied our decisions in the same way in every file. | Every change was reviewed by the team (review marks, Git diff). Traces were checked with a script (traceability matrix, section 1.3). |
| **Layout** | Antigravity; Claude Code (Anthropic, Claude Opus 5.5) | Converted the `.docx` drafts to Markdown and sorted them into the folder structure, drew our domain, goal and use case models in draw.io, and laid out the consolidated PDF. | Converted files compared with the originals; diagrams compared with our models. |
| **Survey counts** | Claude Code (Anthropic, Claude Opus 5.5) | Counted the anonymous answers (without IDs and timestamps) and formatted the counts as the results table of the V&V report. | The team checked the counts against the export and drew the conclusions itself; the export stays with the team and is not part of the deliverables. |
| **Comparison draft** (not submitted) | Google Gemini | Generated a draft of a consolidated specification, which we used only for comparison. | Compared section by section with our artifacts (VC-07). The draft contradicted our decisions and contained false claims, so it was **not** submitted; only a few checked structures were reused (e.g. the table layout of the `UC6` specification). |

**What AI did not do:** AI did not take any decisions, did not rate the stakeholders, did not answer the survey and did not decide what the survey results mean for the requirements (decisions E13, E14). The team chose the scope, the requirements, the priorities and the resolutions of all conflicts and open points, and can explain every requirement.
