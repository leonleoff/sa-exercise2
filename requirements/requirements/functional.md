# Functional Requirements (`Dance Teacher`)

## 1. Overview

This document lists the functional requirements of **Dance Teacher** according to **IEEE Std. 830-1998** (clauses 4.3 and 5.3.2). It is derived from:

- the goal model ([`../models/goal-model.md`](../models/goal-model.md)): goals `G1`–`G4`, tasks `T1`–`T3`
- the use case diagram ([`../models/use-case-diagram.md`](../models/use-case-diagram.md)): `UC1`–`UC8`
- the domain concepts `Learner`, `Dance Routine`, `ReferenceVideo`, `ReferencePoseSequence`, `ReferencePose`, `LearnerPose`

### 1.1 Conventions

- **ID:** `FR-xx`, unique and stable. IDs are never reused. (`✓` marks requirements already reviewed/accepted during draft review; remove checkmarks before final export.)
- **Statement:** Written as "The system shall …" and kept verifiable.
- **Priority** (IEEE 830, 4.3.5.2):
  - **E** = Essential: the software is not acceptable without it.
  - **C** = Conditional: enhances the product, but is not required for acceptance.
  - **O** = Optional: may be worthwhile; the supplier may propose it.
- **Trace:** Reference to the goal(s) (`G*`) and use case(s) (`UC*`) the requirement originates from (backward traceability).
- **Verification (V):** `T` = Test (automated or manual), `D` = Demonstration, `I` = Inspection.
- **`[A]`** marks a concrete value that is an **assumption** and must be validated in Task 9 (see 4.3.3.1 TBD rule).
- Numeric quality targets (latency, FPS, accuracy) are **not** specified here but in [`non-functional.md`](non-functional.md).

### 1.2 Terminology

| Term | Meaning in this document |
| :--- | :--- |
| Learner | The person practicing in front of the camera (`SH-03`, primary actor in the use case diagram) |
| ReferenceVideo | Video of a single dancer performing the Dance Routine |
| ReferencePose | Key pose (skeleton) extracted from the ReferenceVideo, with timestamp and order index |
| Dance Routine | Short dance choreography the Learner wants to learn, with a name; based on one ReferenceVideo and has exactly one ReferencePoseSequence |
| ReferencePoseSequence | Stored, ordered sequence of at least 2 ReferencePoses that the system extracts from the ReferenceVideo of a Dance Routine |
| LearnerPose | Normalized skeleton of the Learner, extracted from a camera frame |
| Active ReferencePose | The ReferencePose the Learner currently has to match |
| Match | State in which the similarity between LearnerPose and the Active ReferencePose is at or above the match threshold |

---

## 2. Functional Requirements

### 2.1 Import Reference Dance Video (`UC1`, `G2.1`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| ✓ **FR-01** | The system shall allow the Learner to import a ReferenceVideo from a local video file. | E | UC1, G2.1 | T |
| ✓ **FR-02** | The system shall accept at least the video format MP4. `[A]` | E | UC1, G2.1 | T |
| ~~FR-03~~ | *Withdrawn (decision E2): import by URL is out of scope; only local video files are imported (FR-01).* | – | UC1 | – |
| ✓ **FR-04** | The system shall let the Learner enter a name for the Dance Routine during import; if none is given, the system shall use the file name. | E | UC1, UC3 | T |
| ✓ **FR-05** | If the selected file cannot be read, has an unsupported format, or contains no video stream, the system shall reject the import and display an error message naming the cause. | E | UC1 | T |
| **FR-06** | The system shall check the imported video for exactly one person and warn the Learner if no person or more than one person is detected in the sampled frames. | C | UC1, G2.1 | T |
| ✓ **FR-07** | The system shall store the imported ReferenceVideo on the local device. | E | UC1, G4 | I |

### 2.2 Extract Reference Poses (`UC2`, `G2.1`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| ✓ **FR-08** | After a successful import, the system shall automatically start the extraction of ReferencePoses from the ReferenceVideo. | E | UC1 «include» UC2, G2.1 | D |
| ✓ **FR-09** | The system shall estimate the body pose (skeleton landmarks) for the frames of the ReferenceVideo. | E | UC2, G2.1 | T |
| ✓ **FR-10** | The system shall detect key poses in the ReferenceVideo and store each as a ReferencePose with timestamp and order index. | E | UC2, G2.1 | T |
| ✓ **FR-11** | The system shall order the ReferencePoses of a ReferencePoseSequence chronologically by their timestamp in the ReferenceVideo. | E | UC2, G3.1 | T |
| **FR-12** | The system shall display the progress of the extraction to the Learner. | C | UC2 | D |
| **FR-13** | The system shall allow the Learner to cancel a running extraction; on cancellation no partial ReferencePoseSequence and no Dance Routine shall be stored. | C | UC2 | T |
| ✓ **FR-14** | If the extraction finds fewer than 2 ReferencePoses, the system shall not save the Dance Routine and shall inform the Learner of the reason. `[A]` | E | UC2 | T |
| ✓ **FR-15** | The system shall extract ReferencePoses once per ReferenceVideo and persist the resulting ReferencePoseSequence locally, so that no re-extraction is required for later practice sessions. | E | UC2, UC3, G2.1 | T |

### 2.3 Select Dance Routine (`UC3`, `G3`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| ✓ **FR-16** | The system shall display a list of all stored Dance Routines with their names. | E | UC3 | D |
| ✓ **FR-17** | The system shall allow the Learner to select exactly one Dance Routine from the list to start practicing. | E | UC3 | D |
| ✓ **FR-18** | If no Dance Routine is stored, the system shall inform the Learner and offer the import of a ReferenceVideo (UC1). | E | UC3, UC1 | T |
| ✓ **FR-19** | The system shall allow the Learner to delete a stored Dance Routine together with its ReferenceVideo and ReferencePoseSequence. | C | UC3, G4 | T |

### 2.4 Calibrate Camera Setup (`UC4`, `G2.2`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| ✓ **FR-20** | The system shall list the available cameras and allow the Learner to select one. | E | UC4 | T |
| ✓ **FR-21** | The system shall display a live camera preview during calibration. | E | UC4 | D |
| ✓ **FR-22** | The system shall check during calibration whether the Learner's full body (all landmarks required for comparison) is visible with a confidence above a defined visibility threshold `[A]`, and shall display the result. | E | UC4, G2.2 | T |
| ✓ **FR-23** | If the full body is not visible, the system shall display a hint on how to correct it (e.g. "Step back", "Move into the frame"). | C | UC4 | T |
| ✓ **FR-24** | The system shall verify that the pose estimation model is loaded and operational before calibration is reported as successful. | E | UC4, G2.2 | T |
| ✓ **FR-25** | The system shall not start a practice session (UC5) until calibration was passed; the Learner may explicitly override this with a warning. | C | UC4, UC5 | T |
| ✓ **FR-26** | If no camera is available or camera access is denied, the system shall display an error message with instructions on how to resolve it. | E | UC4 | T |

### 2.5 Practice Dance Routine Step-by-Step (`UC5`, `G2.2`, `G2.3`, `G3.1`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| ✓ **FR-27** | The system shall continuously capture frames from the selected camera during a practice session. | E | UC5, G2.2 | D |
| ✓ **FR-28** | The system shall extract a LearnerPose from the captured camera frames. | E | UC5, G2.2 | T |
| ✓ **FR-29** | The system shall smooth the landmarks over consecutive frames and normalize the LearnerPose (at least with respect to position and body size in the image) before comparison. | E | UC5, G2.2, T1, QG2 | T |
| ✓ **FR-30** | The system shall normalize ReferencePoses in the same way as LearnerPoses so both are comparable. | E | UC5, G2.2, T1 | T |
| ✓ **FR-31** | The system shall display the live camera view with the Learner's tracked skeleton overlaid. | E | UC5, G2.3 | D |
| ✓ **FR-32** | The system shall display the Active ReferencePose (target skeleton) and the corresponding ReferenceVideo frame next to the camera view. | E | UC5, G3.1 | D |
| ✓ **FR-33** | The system shall present the ReferencePoses of the selected Dance Routine one after another in chronological order (Pose-by-Pose progression). | E | UC5, G3.1 | T |
| ✓ **FR-34** | The system shall advance to the next ReferencePose only after the LearnerPose matched the Active ReferencePose for at least a defined hold duration. `[A: 0.5 s]` | E | UC5, G3.1 | T |
| ✓ **FR-35** | The system shall display the current progress in the Dance Routine. | E | UC5 | D |
| ✓ **FR-36** | After the last ReferencePose was matched, the system shall display a completion message and offer to repeat the practice or return to the Dance Routine selection. | E | UC5, UC3 | D |
| ✓ **FR-37** | If the tracking of the Learner is lost (no or low-confidence pose), the system shall indicate this to the Learner and suspend comparison and progression until tracking is restored. | E | UC5, G2.2, QG2 | T |
| ✓ **FR-38** | The system shall start practice sessions at the first ReferencePose of the selected Dance Routine. | E | UC5 | T |

### 2.6 Receive Real-Time Pose Feedback (`UC6`, `G2.3`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| ✓ **FR-39** | The system shall compute, for every processed frame, a similarity score between the LearnerPose and the Active ReferencePose and display it as a percentage (0–100 %). | E | UC5 «include» UC6, G2.3 | T |
| ✓ **FR-40** | The system shall visualize the deviation per body part (e.g. limbs/joints) using colors (at least: matching / small deviation / large deviation) in the skeleton overlay. | E | UC6, G2.3 | T |
| **FR-41** | The system shall display, for each body part for which a deviation from the Active ReferencePose was determined, a textual hint stating that this body part does not match (e.g. "Left elbow does not match"). | C | UC6, G2 | T |
| ✓ **FR-42** | The system shall use a (configurable) match threshold for the similarity score to decide whether a pose is matched. Default: 80 %. `[A]` | E | UC6, G3.1 | T |
| ✓ **FR-43** | The system shall update the displayed feedback continuously while the Learner moves. | E | UC6, G2.3, QG1 | D |
| ✓ **FR-44** | The system shall suppress corrective feedback and show a tracking-quality hint when the landmark confidence of relevant body parts is below the visibility threshold. | E | UC6, G2.2, QG2 | T |

### 2.7 Receive Timing Feedback (`UC7`, removed)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| ~~FR-45~~ | *Withdrawn (decision E3): timing feedback is out of scope (future work). In Pose-by-Pose progression the Learner holds each pose until it is matched, so there is no rhythm to compare.* | – | UC7 | – |

> **Note:** `UC7` is removed from the use case model (decision E3). See open issue `OI-01`.

### 2.8 Control Practice Playback (e.g. Using a controller / presenter) (`UC8`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| ✓ **FR-46** | The system shall allow the Learner to pause and resume a practice session. | E | UC8 | T |
| *FR-47* | The system shall allow the Learner to repeat the Active ReferencePose, i.e. reset its match state. | E | UC8 | T |
| ✓ **FR-48** | The system shall allow the Learner to jump to the previous or next ReferencePose manually. | C | UC8 | T |
| ✓ **FR-49** | The system shall allow the Learner to restart the practice from the first ReferencePose. | C | UC8 | T |
| ✓ **FR-50** | The system shall allow the Learner to end a practice session at any time and return to the Dance Routine selection. | E | UC8, UC3 | T |
| ✓ **FR-51** | While a practice session is paused, the system shall not advance to the next ReferencePose and shall not count time towards the hold duration (FR-34). | E | UC8, UC5 | T |

### 2.9 Local Operation and Data Handling (`G4`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| ✓ **FR-52** | The system shall perform pose estimation, pose comparison and rendering on the Learner's laptop without sending camera frames or poses to external servers. | E | G4, QG4 | I |
| ✓ **FR-53** | The system shall not store the camera feed of the Learner persistently; only the Dance Routines (name, ReferenceVideo and ReferencePoseSequence) shall be stored. | E | G4, QG4 | I |
| ~~FR-54~~ | *Withdrawn (decision E2): without URL import the system does not use the network at all (see FR-52, NFR-37, NFR-38).* | – | G4 | – |

### 2.10 Extensibility of Learning Modes (`G3.2`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| *FR-55* | The system shall provide Pose-by-Pose progression (FR-33, FR-34) as the learning mode in the first release. | E | G3.1 | D |
| **FR-56** | The system shall offer a visible learning mode setting that shows the active learning mode, so further modes can be added without changing the other practice functions. | O | G3.2, T3, QG3 | I |

---

## 3. Traceability Overview (backward)

### 3.1 Use Case → Requirements

| Use Case | Requirements |
| :--- | :--- |
| UC1 Import Reference Dance Video | FR-01, FR-02, FR-04 – FR-08 |
| UC2 Extract Reference Poses | FR-08 – FR-15 |
| UC3 Select Dance Routine | FR-04, FR-15 – FR-19, FR-36, FR-50 |
| UC4 Calibrate Camera Setup | FR-20 – FR-26 |
| UC5 Practice Dance Routine Step-by-Step | FR-25, FR-27 – FR-39, FR-51 |
| UC6 Receive Real-Time Pose Feedback | FR-39 – FR-44 |
| UC7 Receive Timing Feedback (removed, E3) | – |
| UC8 Control Practice Playback | FR-46 – FR-51 |

### 3.2 Goal → Requirements

| Goal | Requirements |
| :--- | :--- |
| G1 Enable Self-Guided Dance Practice | all (root goal) |
| G2 Provide Corrective Movement Feedback | FR-41 and FR-09 – FR-10, FR-28 – FR-31, FR-39 – FR-44 |
| G2.1 Extract ReferencePoses | FR-01, FR-02, FR-06 – FR-10, FR-15 |
| G2.2 Track & Normalize LearnerPose | FR-22, FR-24, FR-27 – FR-30, FR-37, FR-44 |
| G2.3 Compare Poses & Overlay Skeleton | FR-31, FR-39 – FR-40, FR-43 |
| G3.1 Pose-by-Pose Progression | FR-11, FR-32 – FR-34, FR-38, FR-42, FR-55 |
| G3.2 Alternative Learning Modes | FR-56 |
| G4 Operate Locally on One Laptop | FR-07, FR-19, FR-52, FR-53 |
| T1 Filter & Normalize Pose Landmarks | FR-29, FR-30 |
| T2 Ports & Adapters, T3 Strategy Pattern | architectural tasks, covered by non-functional requirements (QG3) and not stated as functional requirements |

---

## 4. Open Issues and Inconsistencies (input for Tasks 9 and 10)

| ID | Issue | Affected | Proposal |
| :--- | :--- | :--- | :--- |
| **OI-01** | **UC7 (timing feedback) and UC8 (playback control) have no supporting goal** in the goal model, and the goal model has no beat or timing concept. | FR-45, FR-46 – FR-51 | **UC7: decided (E3):** removed, `FR-45` withdrawn. **UC8:** still open, add a supporting goal. Goal model revision trigger 1 applies. |
| **OI-02** | **UC4 (calibration) has no explicit goal**; it is closest to `G2.2`. | FR-20 – FR-26 | Add a sub-goal "Validate Camera Setup" under `G2.2` or document the mapping to `G2.2`. |
| **OI-03** | **"Real-time" is questioned** in the use case notes. Goal model quality goal `QG1` (Fast Feedback) has no measurable value yet. | FR-39, FR-43 | **Decided (E4):** real-time is kept. `NFR-01` – `NFR-05` define it from the Learner's view and by observable behaviour, without estimated latency/fps values. |
| **OI-04** | **Skipping vs. matching:** `G3.1` says the system advances *only after* a pose is matched, while `UC8` allows skipping. | FR-34, FR-48 | Clarify that the manual skip is an explicit Learner decision and the only exception. Reflected in FR-48 as `C`; to be validated. |
| **OI-05** | **Terminology:** the use case diagram uses "User", while goal model and domain model use "Learner". | all | **Decided (E1a):** "Learner" is used everywhere. The actor in the diagram is renamed when the diagram is updated. |
| **OI-06** | **Assumed values `[A]`** (formats, threshold 80 %, hold duration 0.5 s, minimum 2 poses, visibility threshold) are not yet validated. | FR-02, FR-14, FR-22, FR-34, FR-42 | Validate with a prototype and with real dancers in Task 9. |
| **OI-07** | **Key pose detection criterion** is not defined (e.g. pause in motion vs. change in joint angles). This is a business rule that is missing in the domain model. | FR-10 | Define the criterion with the domain model owner (Task 4) so FR-10 becomes fully verifiable. |

---

## 5. Open Review Comments

> *Preserved from Google Docs review comments. Remove this section before final submission.*

- **FR-34 (`least a defined hold duration. [A: 0.5 s]` — Aylina, 2026-12-09):** "non-functional? and do we keep the 0.5?"
