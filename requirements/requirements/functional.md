# Functional Requirements (`Dance Teacher`)

## 1. Overview

This document lists the functional requirements of **Dance Teacher** according to **IEEE Std. 830-1998** (clauses 4.3 and 5.3.2). It is derived from:

- the goal model ([`../models/goal-model.md`](../models/goal-model.md)): goals `G1`–`G5`, tasks `T1`–`T3`
- the use case model ([`../models/use-case-diagram.md`](../models/use-case-diagram.md)): `UC1`–`UC10` (`UC7` removed)
- the domain model and its business rules `BR-01`–`BR-09` ([`../models/domain-model.md`](../models/domain-model.md))
- the stakeholder validation survey ([`../validation/verification-validation-report.md`](../validation/verification-validation-report.md))

### 1.1 Conventions

- **ID:** `FR-xx`, unique and stable. IDs are never reused; withdrawn requirements stay in the list with a reference to the decision that withdrew them.
- **Statement:** Written as "The system shall …" and kept verifiable.
- **Priority** (IEEE 830, 4.3.5.2):
  - **E** = Essential: the software is not acceptable without it.
  - **C** = Conditional: enhances the product, but is not required for acceptance.
  - **O** = Optional: may be worthwhile; the supplier may propose it.
- **Trace:** Goal(s) (`G*`), use case(s) (`UC*`) and business rules (`BR-*`) the requirement originates from (backward traceability).
- **Verification (V):** `T` = Test (automated or manual), `D` = Demonstration, `I` = Inspection.
- **`[A]`** marks a concrete value that is an **assumption** (see the V&V report, section 5). All `[A]` values are configurable defaults that are confirmed with the prototype.
- Quality targets (responsiveness, accuracy, usability) are specified in [`non-functional.md`](non-functional.md), not here.

### 1.2 Terminology

The terms follow the glossary in [`../models/domain-model.md`](../models/domain-model.md).

| Term | Meaning in this document |
| :--- | :--- |
| Learner | The person practising in front of the camera (`SH-03`, primary actor) |
| Dance Routine | Short dance choreography the Learner wants to learn, with a name; based on one ReferenceVideo and has exactly one ReferencePoseSequence |
| ReferenceVideo | Local video file showing a single dancer performing the Dance Routine (`BR-08`) |
| ReferencePoseSequence | Stored, ordered sequence of at least 2 ReferencePoses that the system extracts from the ReferenceVideo of a Dance Routine |
| ReferencePose | Characteristic pose (skeleton) extracted from the ReferenceVideo, with timestamp, order index and tolerance (`BR-01`) |
| LearnerPose | Normalized skeleton of the Learner, extracted from a camera frame |
| Active ReferencePose | The ReferencePose the Learner currently has to match |
| Match | The similarity between LearnerPose and Active ReferencePose is at or above the match threshold (`BR-02`) |
| Learning mode | The way the Learner is guided through a Dance Routine: **Pose-by-Pose** (default) or **Section Loop** |
| Section | Consecutive part of a Dance Routine, from a first to a last ReferencePose, practised in Section Loop mode |

---

## 2. Functional Requirements

### 2.1 Import Reference Dance Video (`UC1`, `G2.1`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| **FR-01** | The system shall allow the Learner to import a ReferenceVideo from a local video file. | E | UC1, G2.1 | T |
| **FR-02** | The system shall accept at least the video format MP4 (H.264). `[A]` | E | UC1, G2.1 | T |
| ~~FR-03~~ | *Withdrawn (decision E2): import by URL is out of scope; only local video files are imported (FR-01).* | – | UC1 | – |
| **FR-04** | The system shall let the Learner enter a name for the Dance Routine during import; if none is given, the system shall use the file name. If the name already exists, the system shall ask for a different name and shall never overwrite an existing Dance Routine. | E | UC1, UC3, G2.1 | T |
| **FR-05** | If the selected file cannot be read, has an unsupported format, or contains no video stream, the system shall reject the import and display an error message naming the cause. | E | UC1, G2.1 | T |
| **FR-06** | The system shall check the imported video for exactly one person and warn the Learner if no person or more than one person is detected in the sampled frames; the Learner may then cancel the import or continue. | C | UC1, G2.1, BR-08 | T |
| **FR-07** | The system shall store the imported ReferenceVideo on the local device. | E | UC1, G4 | I |
| **FR-57** | The system shall reject a ReferenceVideo that is longer than the maximum duration (default 3 min `[A]`) and shall name the limit in the error message. | E | UC1, G2.1, BR-07 | T |

### 2.2 Extract Reference Poses (`UC2`, `G2.1`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| **FR-08** | After a successful import, the system shall automatically start the extraction of ReferencePoses from the ReferenceVideo. | E | UC1 «include» UC2, G2.1 | D |
| **FR-09** | The system shall estimate the body pose (skeleton landmarks) for the frames of the ReferenceVideo. | E | UC2, G2.1 | T |
| **FR-10** | The system shall detect ReferencePoses in the ReferenceVideo according to the ReferencePose rule (`BR-01`) and store each with timestamp and order index. | E | UC2, G2.1, BR-01 | T |
| **FR-11** | The system shall order the ReferencePoses of a ReferencePoseSequence chronologically by their timestamp in the ReferenceVideo. | E | UC2, G3.1, BR-06 | T |
| **FR-12** | The system shall display the progress of the extraction to the Learner. | C | UC2, G2.1 | D |
| **FR-13** | The system shall allow the Learner to cancel a running extraction; on cancellation no partial ReferencePoseSequence and no Dance Routine shall be stored. | C | UC2, G2.1 | T |
| **FR-14** | If the extraction finds fewer than 2 ReferencePoses, the system shall not save the Dance Routine and shall inform the Learner of the reason. | E | UC2, G2.1, BR-06 | T |
| **FR-15** | The system shall extract ReferencePoses once per ReferenceVideo and persist the resulting ReferencePoseSequence locally, so that no re-extraction is required for later practice sessions. | E | UC2, UC3, G2.1 | T |

### 2.3 Select and Delete Dance Routines (`UC3`, `UC9`, `G3`, `G4`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| **FR-16** | The system shall display a list of all stored Dance Routines with their names. | E | UC3, G3 | D |
| **FR-17** | The system shall allow the Learner to select exactly one Dance Routine from the list to start practising. | E | UC3, G3 | D |
| **FR-18** | If no Dance Routine is stored, the system shall inform the Learner and offer the import of a ReferenceVideo (UC1). | E | UC3, UC1, G3 | T |
| **FR-19** | The system shall allow the Learner to delete a stored Dance Routine together with its ReferenceVideo and ReferencePoseSequence. | C | UC9, G4 | T |

### 2.4 Calibrate Camera Setup (`UC4`, `G2.4`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| **FR-20** | The system shall list the available cameras and allow the Learner to select one. | E | UC4, G2.4 | T |
| **FR-21** | The system shall display a live camera preview during calibration. | E | UC4, G2.4 | D |
| **FR-22** | The system shall check during calibration whether the Learner's full body (all landmarks required for comparison) is visible with a confidence above the visibility threshold (default 0.5 `[A]`), and shall display the result. | E | UC4, G2.4, BR-05 | T |
| **FR-23** | If the full body is not visible, the system shall display a hint on how to correct it (e.g. "Step back", "Move into the frame"). | C | UC4, G2.4 | T |
| **FR-24** | The system shall verify that the pose estimation model is loaded and operational before calibration is reported as successful. | E | UC4, G2.4 | T |
| **FR-25** | The system shall not start a practice session (UC5, UC10) until calibration was passed; the Learner may explicitly override this with a warning. | C | UC4, UC5, G2.4 | T |
| **FR-26** | If no camera is available or camera access is denied, the system shall display an error message with instructions on how to resolve it. | E | UC4, G2.4 | T |
| **FR-58** | The system shall display the live camera view horizontally mirrored by default and allow the Learner to switch the mirroring off. | C | UC4, UC5, G2.3 | T |
| **FR-66** | The system shall state on the calibration screen that camera images are processed only on the Learner's device and are not stored. | C | UC4, G4, QG4 | I |

### 2.5 Practice Dance Routine Step-by-Step (`UC5`, `G2.2`, `G2.3`, `G3.1`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| **FR-27** | The system shall continuously capture frames from the selected camera during a practice session. | E | UC5, UC10, G2.2 | D |
| **FR-28** | The system shall extract a LearnerPose from the captured camera frames. | E | UC5, UC10, G2.2 | T |
| **FR-29** | The system shall smooth the landmarks over consecutive frames and normalize the LearnerPose (at least with respect to position and body size in the image) before comparison. | E | UC5, G2.2, T1, QG2 | T |
| **FR-30** | The system shall normalize ReferencePoses in the same way as LearnerPoses so both are comparable. | E | UC5, G2.2, T1 | T |
| **FR-31** | The system shall display the live camera view with the Learner's tracked skeleton overlaid. | E | UC5, UC10, G2.3 | D |
| **FR-32** | The system shall display the Active ReferencePose (target skeleton) and the corresponding ReferenceVideo frame next to the camera view. | E | UC5, G3.1 | D |
| **FR-33** | The system shall present the ReferencePoses of the selected Dance Routine one after another in chronological order (Pose-by-Pose progression). | E | UC5, G3.1 | T |
| **FR-34** | The system shall advance to the next ReferencePose only after the LearnerPose matched the Active ReferencePose continuously for at least the hold duration (default 0.5 s `[A]`), unless the Learner skips manually (FR-48). | E | UC5, G3.1, BR-03, BR-04 | T |
| **FR-35** | The system shall display the current progress in the Dance Routine. | E | UC5, G3.1 | D |
| **FR-36** | After the last ReferencePose was matched, the system shall display a completion message and offer to repeat the practice or return to the Dance Routine selection. | E | UC5, UC3, G3.1 | D |
| **FR-37** | If the tracking of the Learner is lost (no or low-confidence pose), the system shall indicate this to the Learner and suspend comparison and progression until tracking is restored. | E | UC5, G2.2, QG2, BR-05 | T |
| **FR-38** | The system shall start practice sessions at the first ReferencePose of the selected Dance Routine. | E | UC5, G3.1 | T |
| **FR-59** | The system shall compare the Learner's body sides with the reference dancer's opposite sides by default (mirrored imitation) and allow the Learner to switch to same-side comparison. | C | UC5, UC6, G2.3, BR-09 | T |
| **FR-60** | If the camera becomes unavailable during a practice session, the system shall pause the session, keep the progress, inform the Learner and offer to reconnect the camera or to end the session. | E | UC5, UC10, G2.2 | T |

### 2.6 Receive Real-Time Pose Feedback (`UC6`, `G2.3`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| **FR-39** | The system shall compute, for every processed frame, a similarity score between the LearnerPose and the Active ReferencePose and display it as a percentage (0–100 %). | E | UC5 «include» UC6, G2.3 | T |
| **FR-40** | The system shall visualize the deviation per body part in the skeleton overlay with at least three levels (matching / small deviation / large deviation), using colour and a second cue that does not rely on colour (e.g. line style or label). | E | UC6, G2.3 | T |
| **FR-41** | The system shall display, for each body part for which a deviation from the Active ReferencePose was determined, a textual hint stating that this body part does not match (e.g. "Left elbow does not match"). | C | UC6, G2 | T |
| **FR-42** | The system shall use a configurable match threshold for the similarity score to decide whether a pose is matched (default 80 % `[A]`). | E | UC6, G3.1, BR-02 | T |
| **FR-43** | The system shall update the displayed feedback continuously while the Learner moves (real-time, see NFR-01 – NFR-06). | E | UC6, G2.3, QG1 | D |
| **FR-44** | The system shall exclude body parts whose landmark confidence is below the visibility threshold from the similarity score, suppress corrective feedback for them and show a tracking-quality hint. | E | UC6, G2.2, QG2, BR-05 | T |

### 2.7 Receive Timing Feedback (`UC7`, removed)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| ~~FR-45~~ | *Withdrawn (decision E3): timing feedback is out of scope (future work). In Pose-by-Pose progression the Learner holds each pose until it is matched, so there is no rhythm to compare.* | – | UC7 | – |

### 2.8 Control Practice Playback (`UC8`, `G5`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| **FR-46** | The system shall allow the Learner to pause and resume a practice session. | E | UC8, G5 | T |
| **FR-47** | The system shall allow the Learner to repeat the Active ReferencePose, i.e. reset its match state. | E | UC8, G5 | T |
| **FR-48** | The system shall allow the Learner to jump to the previous or next ReferencePose manually, as an explicit override of match-gated progression. | C | UC8, G5, BR-04 | T |
| **FR-49** | The system shall allow the Learner to restart the practice from the first ReferencePose. | C | UC8, G5 | T |
| **FR-50** | The system shall allow the Learner to end a practice session at any time, release the camera and return to the Dance Routine selection. | E | UC8, UC3, G5 | T |
| **FR-51** | While a practice session is paused, the system shall not advance to the next ReferencePose and shall not count time towards the hold duration (FR-34). | E | UC8, UC5, G5, BR-03 | T |
| **FR-67** | The system shall provide keyboard shortcuts for all control actions during practice (pause, resume, repeat, previous/next ReferencePose, restart, end; FR-46 – FR-50) and shall go to the previous/next ReferencePose when it receives the Page Up/Page Down keys that a standard presenter remote sends, without extra configuration. | C | UC8, G5, QG5 | D |

### 2.9 Local Operation and Data Handling (`G4`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| **FR-52** | The system shall perform pose estimation, pose comparison and rendering on the Learner's laptop without sending camera frames or poses over any network. | E | UC5, UC10, G4, QG4 | I |
| **FR-53** | The system shall not store the camera feed of the Learner persistently; only the Dance Routines (name, ReferenceVideo and ReferencePoseSequence) shall be stored. | E | UC5, UC10, G4, QG4 | I |
| ~~FR-54~~ | *Withdrawn (decision E2): without URL import the system does not use the network at all (see FR-52, NFR-37, NFR-38).* | – | G4 | – |

### 2.10 Learning Modes and Section Loop Practice (`UC10`, `G3`, `G3.2`)

| ID | Requirement | Prio | Trace | V |
| :--- | :--- | :---: | :--- | :---: |
| **FR-55** | The system shall provide Pose-by-Pose progression (FR-33, FR-34) as the default learning mode. | E | UC5, G3.1 | D |
| **FR-56** | The system shall let the Learner choose the learning mode (Pose-by-Pose or Section Loop) before a practice session starts and shall show the active learning mode during practice. | C | UC5, UC10, G3, T3 | T |
| **FR-61** | In Section Loop mode, the system shall let the Learner select a section of the Dance Routine by its first and last ReferencePose. | C | UC10, G3.2 | T |
| **FR-62** | In Section Loop mode, the system shall play the part of the ReferenceVideo that belongs to the selected section repeatedly, at a playback speed chosen by the Learner (at least 100 %, 75 % and 50 % `[A]`). | C | UC10, G3.2 | T |
| **FR-63** | During a Section Loop round, the system shall show the Learner's skeleton overlay but no corrective hints. | C | UC10, G3.2 | D |
| **FR-64** | After each Section Loop round, the system shall display for each ReferencePose of the section whether the Learner matched it within a time window around the moment it appears in the played video (default ±0.5 s `[A]`) and shall name the body part with the largest deviation for each ReferencePose that was not matched. | C | UC10, G3.2, G2.3, BR-02 | T |
| **FR-65** | Between Section Loop rounds, the system shall allow the Learner to repeat the round, change the section or the playback speed, or end the practice. | C | UC10, G3.2, G5 | T |

---

## 3. Traceability Overview (backward)

The complete forward and backward traceability (goals ↔ use cases ↔ FRs ↔ NFRs) is in [`../traceability/traceability-matrix.md`](../traceability/traceability-matrix.md).

### 3.1 Use Case → Requirements

| Use Case | Requirements |
| :--- | :--- |
| UC1 Import Reference Dance Video | FR-01, FR-02, FR-04 – FR-08, FR-18, FR-57 |
| UC2 Extract Reference Poses | FR-08 – FR-15 |
| UC3 Select Dance Routine | FR-04, FR-15 – FR-18, FR-36, FR-50 |
| UC4 Calibrate Camera Setup | FR-20 – FR-26, FR-58, FR-66 |
| UC5 Practice Dance Routine Step-by-Step | FR-25, FR-27 – FR-39, FR-51 – FR-53, FR-55, FR-56, FR-58 – FR-60 |
| UC6 Receive Real-Time Pose Feedback | FR-39 – FR-44, FR-59 |
| UC7 Receive Timing Feedback (removed, E3) | – |
| UC8 Control Practice Playback | FR-46 – FR-51, FR-67 |
| UC9 Delete Dance Routine | FR-19 |
| UC10 Practice Section in Loop | FR-25, FR-27, FR-28, FR-31, FR-52, FR-53, FR-56, FR-60 – FR-65 |

### 3.2 Goal → Requirements

| Goal | Requirements |
| :--- | :--- |
| G1 Enable Self-Guided Dance Practice | all (root goal) |
| G2 Provide Corrective Movement Feedback | FR-41 and the requirements of G2.1 – G2.4 |
| G2.1 Extract ReferencePoses | FR-01, FR-02, FR-04 – FR-10, FR-12 – FR-15, FR-57 |
| G2.2 Track & Normalize LearnerPose | FR-27 – FR-30, FR-37, FR-44, FR-60 |
| G2.3 Compare Poses & Overlay Skeleton | FR-31, FR-39, FR-40, FR-43, FR-58, FR-59, FR-64 |
| G2.4 Validate Camera Setup | FR-20 – FR-26 |
| G3 Progress Through Dance Routine | FR-16 – FR-18, FR-56 |
| G3.1 Pose-by-Pose Progression | FR-11, FR-32 – FR-36, FR-38, FR-42, FR-55 |
| G3.2 Section Loop Practice | FR-61 – FR-65 |
| G4 Operate Locally on One Laptop | FR-07, FR-19, FR-52, FR-53, FR-66 |
| G5 Learner Controls Practice | FR-46 – FR-51, FR-65, FR-67 |
| T1 Filter & Normalize Pose Landmarks | FR-29, FR-30 |
| T2 Decouple Camera and Pose Estimation, T3 Make Learning Modes Pluggable | architectural tasks; covered by NFR-41 – NFR-44 (QG3), FR-56 |

### 3.3 Business Rule → Requirements

| Business rule | Requirements |
| :--- | :--- |
| BR-01 ReferencePose rule | FR-10 |
| BR-02 Match threshold | FR-42, FR-64 |
| BR-03 Hold duration | FR-34, FR-51 |
| BR-04 Match-gated progression | FR-34, FR-48 |
| BR-05 Visibility | FR-22, FR-37, FR-44 |
| BR-06 At least 2 ReferencePoses | FR-11, FR-14 |
| BR-07 Maximum video length | FR-57 |
| BR-08 Exactly one dancer | FR-06 |
| BR-09 Side mapping | FR-59 |

---

## 4. Resolved Issues

The issues found while drafting these requirements are resolved as follows. The full issue list is in the V&V report.

| ID | Issue | Resolution |
| :--- | :--- | :--- |
| **OI-01** | UC7 (timing feedback) and UC8 (playback control) had no supporting goal. | UC7 removed (decision E3); goal `G5` "Learner Controls Practice" added for UC8. |
| **OI-02** | UC4 (calibration) had no explicit goal. | Goal `G2.4` "Validate Camera Setup" added. |
| **OI-03** | "Real-time" was questioned and had no measurable value. | Real-time is kept (decision E4); NFR-01 – NFR-06 make it measurable. |
| **OI-04** | Skipping (UC8) contradicted "advance only after a match" (`G3.1`). | Manual skip is the only exception and an explicit Learner action (decision E9, `BR-04`, FR-34, FR-48). |
| **OI-05** | The use case diagram used "User" instead of "Learner". | "Learner" is used everywhere (decision E1a). |
| **OI-06** | Assumed values `[A]` were not validated. | All `[A]` values are configurable defaults; they are listed as remaining assumptions in the V&V report. |
| **OI-07** | The ReferencePose detection criterion was not defined. | ReferencePose rule `BR-01` (decision E8). |
