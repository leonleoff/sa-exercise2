# Domain Model (Dance Teacher)

## 1. Overview & Model Files

This document defines the conceptual domain model and glossary for **Dance Teacher**, establishing a consistent domain vocabulary across all requirements artifacts.

- **Editable Source File:** [`domain-model.drawio`](domain-model.drawio)
- **Visual Diagram Export:** [`domain-model.pdf`](domain-model.pdf)

## 2. Domain Glossary

| Concept | Definition |
| :--- | :--- |
| **Learner** | Person practising a dance routine alone in front of a fixed camera. |
| **Routine** | Short dance choreography the learner wants to learn, defined by a reference video. |
| **ReferenceVideo** | Video of a single dancer uploaded by the learner as the model for the routine. |
| **ReferencePoseFile** | File with the poses extracted from the reference video and the marked key poses. The only link between the reference pipeline and the practice loop. |
| **Pose** | Body posture at one point in time, described by a set of keypoints. |
| **Keypoint** | Position of one body joint (for example knee, elbow) with a confidence value from pose estimation. |
| **ReferencePose** | Pose of the reference dancer extracted from the reference video. |
| **LearnerPose** | Pose of the learner estimated from one camera frame. |
| **KeyPose** | Reference pose marked as characteristic for the routine, with an index and a tolerance. The learner must reproduce it. Specialisation of `ReferencePose`. |
| **PracticeSession** | One practice run of a learner with a routine and a teaching method. |
| **Comparison** | Result of comparing a normalized learner pose with the current key pose, with similarity score and match decision. |
| **Deviation** | Difference in one joint (position or timing) between learner and key pose. |
| **Feedback** | Correction or similarity information shown to the learner, such as the skeleton overlay and hints. |
| **Camera** | *TODO: Added in the latest diagram version (`domain-model.drawio`); add definition.* |
| **CameraFrame** | *TODO: Added in the latest diagram version (`domain-model.drawio`); add definition.* |
| **JointType, DeviationKind, FeedbackKind, SessionState** | Enumerations with the allowed values for joint, deviation kind (`position` or `timing`), feedback kind (`correction`, `similarity`, tracking hint) and session state (`running`, `paused`, `finished`). |

## 3. Open Issues / Revision Notes

- *TODO:* Add definitions for `Camera` and `CameraFrame` to the glossary above.
- *TODO:* Check alignment between diagram attributes and glossary definitions (e.g. `Keypoint` confidence value, `KeyPose` index/tolerance, `FeedbackKind` tracking hint, `KeyPose` detection criterion — see `OI-07` in [`../requirements/functional.md`](../requirements/functional.md)).
- *TODO:* Document key domain constraints and business rules (required by Exercise Sheet 2, Task 4).
