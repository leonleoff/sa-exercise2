# Domain Model (Dance Teacher)

## 1. Overview & Model Files

This document defines the conceptual domain model and glossary for **Dance Teacher**, establishing a consistent domain vocabulary across all requirements artifacts.

- **Editable Source File:** [`domain-model.drawio`](domain-model.drawio)
- **Visual Diagram Export:** [`domain-model.pdf`](domain-model.pdf)

## 2. Domain Glossary

| Concept | Definition |
| :--- | :--- |
| **Learner** | Person practising a Dance Routine alone in front of a fixed camera. |
| **Dance Routine** (`DanceRoutine`) | Short dance choreography the Learner wants to learn, with a name. It is based on one ReferenceVideo and has exactly one ReferencePoseSequence. |
| **ReferenceVideo** | Video of a single dancer uploaded by the Learner as the source of a Dance Routine. |
| **ReferencePoseSequence** | Ordered sequence of at least 2 ReferencePoses that the system extracts once from the ReferenceVideo of a Dance Routine and stores. The only link between the reference pipeline and the practice loop. |
| **Pose** | Body posture at one point in time, described by a set of keypoints. |
| **Keypoint** | Position of one body joint (for example knee, elbow) with a confidence value from pose estimation. |
| **ReferencePose** | Characteristic pose (key pose) of the reference dancer that the system extracts from the ReferenceVideo, with timestamp, order index and tolerance. The Learner must reproduce it. Only these poses are stored. |
| **LearnerPose** | Pose of the learner estimated from one camera frame. |
| **PracticeSession** | One practice run of a Learner with a Dance Routine and a learning mode. |
| **Comparison** | Result of comparing a normalized LearnerPose with the current ReferencePose, with similarity score and match decision. |
| **Deviation** | Difference in the position of one joint between LearnerPose and ReferencePose. |
| **Feedback** | Correction or similarity information shown to the learner, such as the skeleton overlay and hints. |
| **Camera** | *TODO: Added in the latest diagram version (`domain-model.drawio`); add definition.* |
| **CameraFrame** | *TODO: Added in the latest diagram version (`domain-model.drawio`); add definition.* |
| **JointType, DeviationKind, FeedbackKind, SessionState** | Enumerations with the allowed values for joint, deviation kind (`position`), feedback kind (`correction`, `similarity`, tracking hint) and session state (`running`, `paused`, `finished`). |

## 3. Open Issues / Revision Notes

- **Done:** Diagram updated to the terminology decisions E1b–E1d and E3 (see [`../traceability/traceability-matrix.md`](../traceability/traceability-matrix.md)): `Routine` → `DanceRoutine` (with `name`); `ReferencePoseFile` → `ReferencePoseSequence` (a `DanceRoutine` has exactly one `ReferencePoseSequence`, which contains 2..* `ReferencePose`s); `KeyPose` removed, `Comparison` compares a `LearnerPose` against a `ReferencePose`; `ReferencePose` has `timestamp`, `index` and `tolerance`; `timing` removed from `DeviationKind`.
- *TODO:* Add definitions for `Camera` and `CameraFrame` to the glossary above.
- *TODO:* Check alignment between diagram attributes and glossary definitions (e.g. `Keypoint` confidence value, `FeedbackKind` tracking hint, learning mode of `PracticeSession`, ReferencePose detection criterion — see `OI-07` in [`../requirements/functional.md`](../requirements/functional.md)).
- *TODO:* Document key domain constraints and business rules (required by Exercise Sheet 2, Task 4).
