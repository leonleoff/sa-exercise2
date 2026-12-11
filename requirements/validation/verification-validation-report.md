# Verification and Validation Report

This report documents how the requirements and models of **Dance Teacher** were checked (Exercise Sheet 2, Task 9).

- **Verification** ("are we specifying the system right?"): reviews of all artifacts for completeness, consistency, correctness and verifiability, including the check of AI-generated content.
- **Validation** ("are we specifying the right system?"): comparison of goals, scenarios and requirements with real stakeholders (online survey) and reliable sources.

Section 5 separates validated information from remaining assumptions.

## 1. Performed Verification Checks

| ID | Check | Scope | Method | Main findings | Result |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VC-01** | Terminology | All artifacts | Read all artifacts against the glossary; list every name used for the same concept. | "User" vs. "Learner"; four names for the choreography (Routine, ReferencePoseFile, Dance, dance routine); ReferencePose vs. KeyPose; three names for the learning mode; `SH-04` named like the product. | Unified by decisions E1a – E1e. |
| **VC-02** | Completeness of traces | Goal model, use cases, FRs, NFRs | Script over all `Trace` columns: every FR needs a goal and a use case, every NFR an FR or quality goal, no trace to a withdrawn ID. | `UC4` and `UC8` had no goal (`OI-01`, `OI-02`); `FR-19` had no use case; 9 FRs had no goal; `UC7` had no goal. | `G2.4`, `G5`, `UC9` added; traces completed; `UC7` removed (E3). See the coverage check in the traceability matrix. |
| **VC-03** | Consistency of use case specifications and FRs | `UC1`, `UC5`, FRs | Walk through each step and flow and compare it with the FRs. | `UC1` stopped the import if several persons were detected, `FR-06` only warns; `UC5` ended the session, `FR-36` offers repeat or return; `UC5` required calibration, `FR-25` allows an override; `UC5` had no postconditions; `UC6` was not specified. | Specifications rewritten to match the FRs; `UC6` specified. |
| **VC-04** | Verifiability | FRs, NFRs | Check each requirement against IEEE 830 (4.3.7): one requirement, verifiable, verification method named; NFRs need a measurable criterion and context. | `FR-10` and `NFR-15` had no ReferencePose criterion (`OI-07`); real-time values (ms, fps) were guesses (`OI-03`); `NFR-26` mixed detection, pausing and keeping progress; `NFR-32` overlapped with `NFR-22`. | ReferencePose rule `BR-01` (E8); real-time criteria based on user ratings and observable behaviour (E4); `NFR-26` split into `FR-60` + `NFR-26`; `NFR-32` limited to calibration. |
| **VC-05** | Contradictions between artifacts | All artifacts | Compare values and statements that appear in several places. | Maximum video length 3 min (`OC-1`) vs. 5 min (`NFR-51`); skip (`UC8`) vs. "advance only after a match" (`G3.1`); URL import vs. local-only operation; timing feedback vs. Pose-by-Pose; `OC-3` deleted but still referenced by NFR-41 – NFR-49; `JointType` without left/right vs. "Left elbow does not match". | Decisions E7, E9, E2, E3, E10; `BodySide` added to the domain model. |
| **VC-06** | Requirements vs. design | Goal model, NFRs | Look for design decisions written as requirements. | Design patterns ("Ports & Adapters", "Strategy") named in `T2`, `T3` and the NFR overview. | Renamed to the need behind them (E11); patterns are left for Sheet 3. |
| **VC-07** | AI-assisted content | Sources, FRs, NFRs, models, consolidated draft | Every statement in `RS-01` – `RS-12` checked against the linked source; every AI suggestion and every AI-improved text reviewed by the team (review marks, Git diff); an AI-generated draft of the whole specification compared with our artifacts. | The draft specification used its own ID numbering, contradicted team decisions (e.g. URL import, timing feedback, fixed latency values) and contained claims that were not true (e.g. that a grader had audited it, "0 dangling references", "passed after revision"). | Only content that the team checked was taken over (structure of `UC6`, ISO/IEC 25010 table, stakeholder descriptions, ideas for `FR-57`, `FR-58`, `FR-60`). No unverified claim is part of the deliverables. |
| **VC-08** | Format and structure | Deliverable folder | Compare with the folder structure of Sheet 2, Task 11, and with IEEE 830 sections. | Diagram sources missing for goal and use case model; status "TODO" in several files. | All diagrams available as `.drawio` and PDF; TODOs resolved. |

## 2. Consulted Sources and Stakeholders

### 2.1 Sources

The requirements sources `RS-01` – `RS-13` are listed in [`../sources/requirements-sources.md`](../sources/requirements-sources.md). For verification we also used the IEEE Std 830-1998 template and ISO/IEC 25010 as presented in the lecture, and the exercise sheets as the requirements of the Course Supervisor (`SH-05`).

### 2.2 Stakeholder Survey (`RS-13`)

- **Form:** https://tally.so/r/RWPBGj ("How do you practise dancing?"), about 4 minutes, collected in December 2026.
- **Participants:** n = 30. Role: 24 learners, 5 who learn and teach, 1 who only teaches (`SH-03`, `SH-04`). Experience: 19 more than 3 years, 7 between 1 and 3 years, 4 less than 1 year. Styles: Salsa 22, Bachata 19, Forró 5, Ballroom/Latin 5, Commercial Dance 5, eleven other styles 1–3 each; 29 of 30 dance at least one couple style.
- **Data protection:** the survey was anonymous and asked for no names. IDs and timestamps were removed before the analysis; only counts and paraphrased free text are reported here. The raw export is not part of the deliverables (see the AI usage statement).
- **Not consulted directly:** Dance Creators (`SH-02`); their concerns are covered by copyright law (`RS-07`).

**Results**

| Topic | Result (n = 30 unless stated) |
| :--- | :--- |
| Would use a laptop app that compares the movement with a reference video | 17 yes, 13 no. The 13 "no" still rate automatic feedback 3.4 of 5 on average; 7 of them have no laptop or PC. |
| Helpfulness of automatic feedback (1–5) | average 3.9, median 4; 22 of 30 rate 4 or 5 |
| "The camera image must never leave my computer" (1–5) | average 3.8, median 4; 20 of 30 rate 4 or 5 |
| Preferred practice mode (rank 1 = most useful) | Section Loop average rank 1.4 (23× first); full run with replay 2.7 (2× first); full run with live hints 2.8 (2× first); Pose-by-Pose 3.1 (3× first, 14× last) |
| When feedback helps most | after each section 24, during the movement 6 |
| How they practise outside class (multiple) | with videos 22, mirror 9, not at all 6, other (e.g. social dancing) 3, filming themselves 2, with apps 1 |
| Hardest part when practising alone (22 answers, some name several) | no feedback / not knowing if it is right 8, no partner 7, motivation, time or structure 6, remembering steps and coordination 4 |
| Video sources (multiple) | class recordings 26, YouTube 19, Instagram/TikTok 12, other 2 |
| Devices (multiple) | phone 24, laptop 18, tablet 8, TV 4, PC with webcam 2 |
| Operating system of the 19 laptop or PC users | Windows 9, macOS 6, Linux 4 |
| Installation | step-by-step guide with commands 11, only app store or installer 10, terminal/Git/Docker acceptable 9 |
| Accepted setup time | up to 10 min with a guide 22, must work right after a normal installation 7, up to 30 min 1 |
| Free text | class videos usually show two dancers; a partner cannot be replaced; the app would be used to repeat what was learned in class; dancers often face away from the screen; posture and clean technique are hard to check alone; if the software does not simply work, they keep learning with videos. |

**Limitations:** self-selected sample, not representative; mostly experienced couple dancers (19 of 30 more than 3 years); only one person who only teaches; the questions assumed a laptop. The results show a direction, not proof.

## 3. Identified Issues

| ID | Found by | Issue | Resolution |
| :--- | :--- | :--- | :--- |
| `OI-01` | VC-02 | `UC7` and `UC8` had no supporting goal. | `UC7` removed (E3), `G5` added. |
| `OI-02` | VC-02 | `UC4` had no goal. | `G2.4` added. |
| `OI-03` | VC-04 | Real-time was questioned and had no measurable value. | Kept; NFR-01 – NFR-06 (E4). |
| `OI-04` | VC-05 | Skip vs. match-gated progression. | E9, `BR-04`. |
| `OI-05` | VC-01 | "User" vs. "Learner". | E1a. |
| `OI-06` | VC-04 | Assumed values `[A]` not validated. | Configurable (`NFR-47`); listed as assumption `A4`. |
| `OI-07` | VC-04 | No ReferencePose criterion. | `BR-01` (E8). |
| `NG-01` – `NG-05` | VC-04, VC-05 | Gaps found while writing the NFRs (camera disconnect, colour-only feedback, no video length limit, ReferencePose criterion, real-time reference). | Resolved, see `non-functional.md`, section 4.2. |
| `V-01` | Survey | Section Loop is clearly preferred over Pose-by-Pose; feedback after each section is preferred over live feedback. | Section Loop added as second learning mode (E13, `UC10`, `G3.2`). |
| `V-02` | Survey | 29 of 30 respondents dance couple styles; 26 of 30 learn from class recordings, which show two dancers. | Solo only, one dancer per ReferenceVideo, one role at a time (E14, `BR-08`, `SC-04`); documented as limitation. |
| `V-03` | Survey | A third of the respondents only install from an app store or installer; 29 of 30 accept at most 10 min of setup. | `NFR-53` added (installer, 10 min), `QG5` added. |
| `V-04` | Survey | Laptop users also use Linux (4 of 19). | Linux added to `NFR-48`. |
| `V-05` | Survey | 24 of 30 would also use a phone; 11 have no laptop or PC. | Out of scope (E4b); documented as future work. |
| `V-06` | Survey | Respondents want to record a full run and replay it, but also want camera images never to leave the computer. | No recording in the first release (`FR-53`); conflict `SC-05`. |
| `V-07` | Survey | Live hints were rarely ranked first (2 of 30); dancers often face away from the screen. | Live overlay kept in Pose-by-Pose (the Learner holds the pose facing the screen); its usefulness is checked in the usability test (`NFR-01`, `NFR-31`). Remaining risk, see `A10`. |

## 4. Validation Results

**Confirmed by the survey**

- The core problem: practising alone gives no feedback (most frequent "hardest part", together with "no partner"); automatic feedback is rated helpful (3.9 of 5, 22 of 30 rate it 4 or 5). Supports `G1`, `G2`.
- Practising with videos is common (22 of 30), apps are hardly used (1 of 30). Supports the idea of importing own ReferenceVideos (`UC1`).
- Privacy of camera images matters (20 of 30 rate it 4 or 5). Supports `G4`, `QG4`, `FR-52`, `FR-53`.
- 19 of 30 would practise with a laptop or PC. Supports the scope of one laptop with one camera for the first release; the phone is named even more often (24 of 30) and stays future work (`V-05`).
- Setup up to 10 minutes with a guide is accepted by 22 of 30. Supports `NFR-30`.

**Changed because of the survey**

- Section Loop added as a second learning mode (E13): goal `G3.2`, use case `UC10`, `FR-61` – `FR-65`, `NFR-52`, domain concept `Section`.
- Solo restriction made explicit as a business rule and limitation (E14).
- Quality goal `QG5` (easy to use while dancing) and `NFR-53` (installer) added; Linux added to `NFR-48`.

**Deliberately not changed**

- **Pose-by-Pose stays the default learning mode (priority E).** It is the core idea of the project and the mode whose behaviour can be verified most clearly. The survey ranks it last on average (3× first, 14× last), so Section Loop is offered as an alternative; whether Pose-by-Pose is useful is checked in the usability test (`A10`).
- **Phone, tablet and TV** stay out of scope (one laptop with one camera, E4b).
- **Videos with two dancers** stay out of scope (E14).

## 5. Validated Information vs. Remaining Assumptions

| ID | Statement | Status | Evidence / next step |
| :--- | :--- | :--- | :--- |
| **A1** | Dance Teacher runs locally; camera images and videos do not leave the Learner's computer. | **Validated as a need** (survey: 20 of 30 rate it important). Technical feasibility (`NFR-38`) is an assumption until the prototype. | Survey; prototype |
| **A2** | Learners import their own reference videos and are responsible for having the rights to use them. | Assumption | `RS-07`; not validated with Dance Creators |
| **A3** | Legal reading of GDPR, UrhG and EU AI Act (`RS-06` – `RS-08`) is our own assessment, not legal advice. | Assumption | `sources/requirements-sources.md` |
| **A4** | All values marked `[A]` (format MP4, maximum 3 min, match threshold 80 %, hold duration 0.5 s, visibility threshold 0.5, ReferencePose rule values, minimum 2 poses, Section Loop window ±0.5 s and speeds, test thresholds in the NFRs). | Assumption; configurable (`NFR-47`) | Calibrate with the prototype and the `OC-2` recordings |
| **A5** | The Learner clears the practice area; the system does not need safety functions. | Assumption | Reason for not selecting ISO/IEC 25010 *Safety* |
| **A6** | Learners have a laptop with a webcam. | **Partly validated:** 19 of 30 would practise with a laptop or PC; 11 would use only a phone, tablet or TV. | Survey |
| **A7** | Learners can get ReferenceVideos that show only one dancer. | **Not validated / at risk:** 26 of 30 respondents learn from class recordings, which usually show two dancers. | Survey; ask teachers for single-role recordings; future work |
| **A8** | Pose estimation, comparison and rendering run in real time on an ordinary CPU-only laptop. | Assumption | Prototype; `NFR-01` – `NFR-06` |
| **A9** | Learners accept a setup of up to 10 minutes. | **Validated** (22 of 30; 7 expect it to work right after installation, 1 accepts up to 30 min). | Survey; `NFR-30`, `NFR-53` |
| **A10** | Live feedback is useful in Pose-by-Pose mode, because the Learner holds the pose facing the screen. | Assumption; the survey shows a preference for feedback after each section. | Usability test (`NFR-01`, `NFR-31`) |
| **A11** | Section Loop is the preferred learning mode. | **Validated** for the respondents (23 of 30 rank it first); self-selected sample. | Survey |
| **A12** | A mirrored camera view and mirrored side mapping match how dancers practise. | Supported by competing products (`RS-05`) and mirror use (9 of 30 practise in front of a mirror); not asked directly. | Usability test |
