# Goal Model (Dance Teacher)

## 1. Overview & Model Files

This goal model defines the goals, quality goals, refinements, tasks and trade-offs of **Dance Teacher**. It is derived from the project idea (PIBA, `RS-01`), the stakeholder concerns (`SH-01`–`SH-05`), the domain model and the other requirements sources (`RS-02`–`RS-12`), and was revised after the validation survey (see [`../validation/verification-validation-report.md`](../validation/verification-validation-report.md)).

- **Notation:** iStar 2.0 as presented in the lecture (actor, goal, quality goal, task, resource, AND/OR refinement, help/hurt contribution, dependency).
- **Editable Source File:** [`goal-model.drawio`](goal-model.drawio) (draw.io). The first version was drawn with piStar; it was redrawn in draw.io because the piStar source file was not kept.
- **Visual Diagram Export:** [`goal-model.pdf`](goal-model.pdf) and [`goal-model.svg`](goal-model.svg)

### Scope Boundaries

- **In Scope:** Solo practice of short dance routines (at most 3 min) with one fixed camera and the Learner's full body visible; local execution on a single laptop; ReferencePose extraction from a local ReferenceVideo with one dancer; real-time skeleton overlay and pose comparison; the learning modes *Pose-by-Pose* and *Section Loop*.
- **Out of Scope:** Machine-learning model training; dancing with a partner in front of the camera and reference videos with two or more dancers (couple dances are practised one role at a time, decision E14); group dancing; multiple cameras or a smartphone as camera (future work, decision E4b); import by URL (decision E2); timing/rhythm feedback (future work, decision E3); detailed grading of dance technique.

## 2. Actors & Strategic Dependencies

| Actor | Role in Goal Model |
| :--- | :--- |
| **Learner** (`SH-03`) | Solo dancer practising Dance Routines independently at home. |
| **Dance Teacher** (system) | Local desktop application providing pose tracking, comparison and corrective feedback. |

- **Learner → Dance Teacher (goal dependency):** *Self-Guided Dance Practice*. The Learner relies on the system to practise without an instructor (`G1`).
- **Dance Teacher → Learner (resource dependency):** *ReferenceVideo & Full-Body Camera Feed*. The system relies on the Learner to provide a single-dancer ReferenceVideo and to stand fully visible in front of the camera (`G2.1`, `G2.4`).

## 3. Goals, Sub-Goals, and Tasks

| ID | Element Name | Type | Refinement / Parent | Description |
| :--- | :--- | :--- | :--- | :--- |
| **G1** | Enable Self-Guided Dance Practice | Goal | Root goal (dependum of the Learner) | Support solo Learners in practising and self-correcting short dance routines without a human instructor. |
| **G2** | Provide Corrective Movement Feedback | Goal | AND child of `G1` | Compare the Learner's movement with the ReferencePoses and show similarity and corrections. |
| **G2.1** | Extract ReferencePoses from ReferenceVideo | Goal | AND child of `G2` | Process an imported ReferenceVideo once to detect and store its ReferencePoses. |
| **G2.2** | Track & Normalize LearnerPose | Goal | AND child of `G2` | Continuously capture camera frames and extract a normalized LearnerPose locally. |
| **G2.3** | Compare Poses & Overlay Skeleton | Goal | AND child of `G2` | Overlay the tracked skeleton on the camera view, compare the LearnerPose with the ReferencePose and show feedback. |
| **G2.4** | Validate Camera Setup | Goal | AND child of `G2` | Make sure before practice that the camera works and the Learner's full body is visible. Added for `UC4` (`OI-02`). |
| **G3** | Progress Through Dance Routine | Goal | AND child of `G1` | Guide the Learner through the ReferencePoses of a Dance Routine in one of the learning modes. |
| **G3.1** | Pose-by-Pose Progression | Goal | OR child of `G3` | Present ReferencePoses one at a time and advance only after the current pose is matched (default mode). |
| **G3.2** | Section Loop Practice | Goal | OR child of `G3` | Play a section of the Dance Routine in a loop at a chosen speed and give feedback after each round (decision E13). |
| **G4** | Operate Locally on One Laptop | Goal | AND child of `G1` | Run pose estimation, comparison and rendering locally on a single laptop without a network. |
| **G5** | Learner Controls Practice | Goal | AND child of `G1` | Let the Learner pause, repeat, skip, restart and end practice while standing away from the laptop. Added for `UC8` (`OI-01`). |
| **T1** | Filter & Normalize Pose Landmarks | Task | AND child of `G2.2` | Smooth and normalize raw pose landmarks across frames to stabilize the comparison. |
| **T2** | Decouple Camera and Pose Estimation behind Own Interfaces | Task | AND child of `G2.2` | Access the camera and the pose-estimation library only through own interfaces, so both can be replaced (for example by a video file for tests). |
| **T3** | Make Learning Modes Pluggable | Task | No refinement; contributes to `QG3` | Keep the learning modes (`G3.1`, `G3.2`) behind a common interface so that further modes can be added without changing the practice functions. |

**Why `G3` is OR-refined:** in one PracticeSession the Learner uses exactly one learning mode. Either mode fulfils `G3`. Section Loop was added because the survey respondents ranked it first (see decision E13); Pose-by-Pose stays the default.

## 4. Quality Goals & Contribution Relationships

| ID | Quality Goal | Incoming Contributions | Trade-Off / Rationale |
| :--- | :--- | :--- | :--- |
| **QG1** | Fast Feedback | `T1` (hurt) | Filtering over several frames delays the overlay. Feedback must still arrive while the Learner holds the pose (`NC-01`). |
| **QG2** | Robustness Against Tracking Noise | `T1` (help) | Filtering and normalization suppress jitter, so tracking noise does not trigger false corrections. |
| **QG3** | Easy Extensibility | `T2` (help), `T3` (help) | Own interfaces for camera and pose estimation (`T2`) and pluggable learning modes (`T3`) allow extensions without changing the core. |
| **QG4** | Privacy & Local Data Control | `G4` (help) | Running completely locally keeps camera images and ReferenceVideos on the Learner's device (`A1`, `RS-06`). |
| **QG5** | Easy to Use While Dancing | `G5` (help) | The Learner stands about 2 m from the screen and cannot use the mouse; controls by keyboard or presenter remote (`G5`) and readable feedback keep practice usable. Added after the survey (setup and use without help). |

The quality goals are refined into measurable non-functional requirements in [`../requirements/non-functional.md`](../requirements/non-functional.md).

## 5. Revision History and Triggers

**Revisions in this version** (see the decision log in [`../traceability/traceability-matrix.md`](../traceability/traceability-matrix.md)):

- Labels updated to the terminology decisions E1c/E1d (`G2.1` "ReferencePoses", learning modes).
- `G2.4` added because `UC4` had no goal (`OI-02`); `G5` added because `UC8` had no goal (`OI-01`).
- `G3.2` changed from "Alternative Learning Modes" (placeholder) to the concrete mode "Section Loop Practice" (decision E13).
- `T2` and `T3` renamed so that they describe the need, not a design pattern (decision E11). `T2` is now a refinement of `G2.2`.
- `QG5` added for usability concerns from the survey.

**Triggers.** The goal model is updated whenever:

1. Use cases or functional requirements introduce features without a supporting goal.
2. Non-functional requirements or prototype measurements reveal new conflicts, especially between `QG1` and `QG2`.
3. Stakeholder analysis or validation changes priorities or scope assumptions.
