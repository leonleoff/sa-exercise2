# Goal Model (Dance Teacher)

## 1. Overview & Model Files

This goal model defines the objectives, quality goals, refinements, architectural tasks, and trade-offs for **Dance Teacher**, derived from the project idea (PIBA, RS-01), stakeholder roles (`SH-01`–`SH-05`), domain model concepts (`Learner`, `Dance Routine`, `ReferenceVideo`, `ReferencePose`, `LearnerPose`), and external requirements sources (`RS-02`–`RS-12`).

- **Modeling Notation:** i* / piStar (Actor, Goal, Quality Goal, Task, Resource, AND/OR refinements, help/hurt contributions, and strategic dependencies).
- **Visual Diagram Export:** [`goal-model.pdf`](goal-model.pdf) (and vector export [`goal-model.svg`](goal-model.svg))
- **Editable Source File:** *TODO: Add `goal-model.json` exported from piStar if available.*
- *TODO:* The diagram still shows the old labels "Extract Key Poses from ReferenceVideo" (`G2.1`) and "Alternative Learning Strategies" (`G3.2`); update them to the terminology decisions E1c/E1d and re-export.

### Scope Boundaries

- **In Scope:** Solo practice of short dance routines using a fixed webcam with the learner's full body visible, local execution on a single laptop, `ReferencePose` extraction from an uploaded `ReferenceVideo`, real-time skeleton overlay and pose comparison, and sequential *Pose-by-Pose* progression.
- **Out of Scope:** Machine-learning model training, partner dancing, multi-camera setups or a smartphone as camera (future work), and detailed grading of dance technique.

## 2. Actors & Strategic Dependencies

| Actor | Role in Goal Model |
| :--- | :--- |
| **Learner** (`SH-03`) | Solo dancer practicing Dance Routines independently at home. |
| **Dance Teacher** (System) | Local desktop application providing pose tracking, comparison, and corrective feedback. |

- **Learner → Dance Teacher (Goal Dependency):** *Self-Guided Dance Practice* — The learner relies on the system to enable independent dance practice (`G1`).
- **Dance Teacher → Learner (Resource Dependency):** *ReferenceVideo & Full-Body Camera Feed* — The system relies on the learner to provide a single-dancer reference video and a full-body webcam feed.

## 3. Goals, Sub-Goals, and Tasks

The table below assigns unique identifiers (`G*` for Goals, `T*` for Tasks) to each element in the diagram so downstream artifacts (Use Cases, Functional Requirements, and the Traceability Matrix) can reference them directly.

| ID | Element Name | Type | Refinement / Parent | Description |
| :--- | :--- | :--- | :--- | :--- |
| **G1** | Enable Self-Guided Dance Practice | Goal | Root Goal (fulfills dependency from Learner) | Support solo learners in practicing and self-correcting short dance routines without a human instructor. |
| **G2** | Provide Corrective Movement Feedback | Goal | AND child of `G1` | Compare the learner's live movements against reference poses and display actionable similarity and corrections. |
| **G2.1** | Extract ReferencePoses from ReferenceVideo | Goal | AND child of `G2` | Process an uploaded `ReferenceVideo` once to detect and store its `ReferencePose`s. |
| **G2.2** | Track & Normalize LearnerPose | Goal | AND child of `G2` | Continuously capture camera frames and extract a normalized `LearnerPose` locally. |
| **G2.3** | Compare Poses & Overlay Skeleton | Goal | AND child of `G2` | Overlay the tracked skeleton on the camera view, compare `LearnerPose` to the active `ReferencePose`, and show feedback. |
| **G3** | Progress Through Dance Routine | Goal | AND child of `G1` | Guide the Learner step by step through the sequence of `ReferencePose`s in a `Dance Routine`. |
| **G3.1** | Pose-by-Pose Progression | Goal | OR child of `G3` | Present `ReferencePose`s sequentially and advance to the next pose only after the current pose is matched. |
| **G3.2** | Alternative Learning Modes | Goal | OR child of `G3` | Support additional interchangeable learning modes in future iterations. |
| **G4** | Operate Locally on One Laptop | Goal | AND child of `G1` | Execute pose estimation, comparison, and UI rendering locally on a single laptop without external servers. |
| **T1** | Filter & Normalize Pose Landmarks | Task | AND child of `G2.2` | Smooth and normalize raw pose landmarks across frames to stabilize pose comparison. |
| **T2** | Isolate Camera & Pose Library via Ports & Adapters | Task | Architectural Task | Decouple camera input and pose-estimation libraries behind clean interfaces so components can be swapped independently. |
| **T3** | Apply Strategy Pattern for Learning Modes | Task | AND child of `G3.2` | Encapsulate learning progression algorithms behind a common strategy interface. |

## 4. Quality Goals & Contribution Relationships

Quality goals (`QG*`) capture key non-functional objectives from the PIBA (`RS-01`) and ISO/IEC 25010 (`RS-12`), along with how concrete goals and architectural tasks help (+) or hurt (-) them.

| ID | Quality Goal | Incoming Contributions | Trade-Off / Rationale |
| :--- | :--- | :--- | :--- |
| **QG1** | Fast Feedback | `T1` (hurt / -) | Temporal filtering and landmark normalization (`T1`) add processing overhead, which can increase latency if over-applied; feedback must still arrive before becoming outdated. |
| **QG2** | Robustness Against Tracking Noise | `T1` (help / +) | Filtering and normalizing landmarks (`T1`) suppresses jitter and prevents tracking noise from triggering false corrections. |
| **QG3** | Easy Extensibility | `G3.2` (help / +), `T2` (help / +), `T3` (help / +) | Separating learning modes via the Strategy pattern (`G3.2`, `T3`) and isolating camera/pose libraries via Ports & Adapters (`T2`) allow extensions without modifying core pipelines. |
| **QG4** | Privacy & Local Data Control | `G4` (help / +) | Running completely locally on one laptop (`G4`) keeps camera streams and reference videos on the Learner's device (`A1`, `RS-06`). |

## 5. Revision Triggers

In accordance with iterative requirements engineering (Sheet 2, Tasks 5 & 10), this goal model will be updated whenever:

1. Downstream use cases (Task 6) or functional requirements (Task 7) introduce features without a supporting goal in this model.
2. Non-functional requirements (Task 8) or prototype benchmarks reveal new conflicts between **Fast Feedback (`QG1`)** and **Robustness Against Tracking Noise (`QG2`)**.
3. Stakeholder analysis (`SH-01`–`SH-05`) or validation feedback (Task 9) changes project priorities or scope assumptions.
