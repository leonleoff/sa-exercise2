# Domain Model (Dance Teacher)

## 1. Overview & Model Files

This document defines the conceptual domain model, the glossary and the business rules of **Dance Teacher**. All other artifacts use these terms.

- **Editable Source File:** [`domain-model.drawio`](domain-model.drawio) (draw.io)
- **Visual Diagram Export:** [`domain-model.pdf`](domain-model.pdf) (UML conceptual class diagram)

The model describes concepts of the problem domain, not software classes. Attributes and enumerations show the information the requirements refer to; they do not fix data types or a design.

## 2. Domain Glossary

| Concept | Definition |
| :--- | :--- |
| **Learner** | Person practising a Dance Routine alone in front of a fixed camera. |
| **Dance Routine** (`DanceRoutine`) | Short dance choreography the Learner wants to learn, with a name. It is based on one ReferenceVideo and has exactly one ReferencePoseSequence. |
| **ReferenceVideo** | Local video file showing a single dancer performing the Dance Routine. The Learner imports it as the source of a Dance Routine. |
| **ReferencePoseSequence** | Ordered sequence of at least 2 ReferencePoses that the system extracts once from the ReferenceVideo of a Dance Routine and stores. It is the only link between the reference pipeline and the practice loop. |
| **Pose** | Body posture at one point in time, described by a set of keypoints. |
| **Keypoint** | Position of one body joint (for example left knee) in the image, with a confidence value from pose estimation. |
| **ReferencePose** | Characteristic pose (key pose) of the reference dancer that the system extracts from the ReferenceVideo, with timestamp, order index and tolerance. The Learner must reproduce it. Only these poses are stored. |
| **LearnerPose** | Pose of the Learner estimated from one camera frame. |
| **Camera** | The one video capture device (built-in webcam or external USB camera) that films the Learner during calibration and practice. |
| **CameraFrame** | A single image captured by the Camera at one point in time. It exists only in memory and is never stored. |
| **PracticeSession** | One practice run of a Learner with a Dance Routine in one learning mode, from start until the Learner ends it or the Dance Routine is completed. |
| **Learning mode** (`LearningMode`) | The way the Learner is guided through a Dance Routine: **Pose-by-Pose** (default; one ReferencePose at a time, advance after a match) or **Section Loop** (a section is played in a loop and evaluated after each round). |
| **Section** | Consecutive part of a Dance Routine, from a first to a last ReferencePose, practised in Section Loop mode at a chosen playback speed. |
| **Comparison** | Result of comparing a normalized LearnerPose with a ReferencePose: similarity score and match decision. |
| **Deviation** | Difference in the position of one joint between LearnerPose and ReferencePose, rated as small or large. |
| **Feedback** | Information shown to the Learner: correction hints, similarity score, tracking hints and, in Section Loop mode, the summary after each round. |
| **Enumerations** | `JointType` (head, shoulder, elbow, wrist, hip, knee, ankle), `BodySide` (left, right, center), `DeviationKind` (position), `Severity` (small, large), `FeedbackKind` (correction, similarity, trackingHint, roundSummary), `SessionState` (running, paused, finished), `LearningMode` (poseByPose, sectionLoop). |

## 3. Business Rules and Constraints

These rules constrain the concepts above. The functional requirements reference them (`Trace` column in [`../requirements/functional.md`](../requirements/functional.md)). Values marked `[A]` are configurable defaults (see `NFR-47`).

| ID | Rule | Concepts | Requirements |
| :--- | :--- | :--- | :--- |
| **BR-01** | **ReferencePose rule.** A ReferencePose is extracted at a moment where the reference dancer briefly holds a pose: the joint motion reaches a local minimum below a motion threshold `[A]`. Two ReferencePoses are at least 0.5 s apart `[A]`. If the dancer does not pause for 2 s `[A]`, a ReferencePose is added at the end of that interval. | ReferencePose, ReferenceVideo | FR-10, NFR-15 |
| **BR-02** | A LearnerPose **matches** a ReferencePose if the similarity score of their Comparison is at or above the match threshold (default 80 % `[A]`). | Comparison | FR-42, FR-64 |
| **BR-03** | In Pose-by-Pose mode, a match counts only after it has been held continuously for the hold duration (default 0.5 s `[A]`). Paused time does not count. | PracticeSession, Comparison | FR-34, FR-51 |
| **BR-04** | In Pose-by-Pose mode, the PracticeSession advances to the next ReferencePose only after a held match, unless the Learner skips manually. Skipping is an explicit Learner action. | PracticeSession, ReferencePose | FR-34, FR-48 |
| **BR-05** | Keypoints with a confidence below the visibility threshold (default 0.5 `[A]`) are excluded from the Comparison and produce no correction, only a tracking hint. | Keypoint, Comparison, Feedback | FR-22, FR-37, FR-44 |
| **BR-06** | A ReferencePoseSequence contains at least 2 ReferencePoses, ordered by their timestamp in the ReferenceVideo. A Dance Routine without a valid ReferencePoseSequence is not stored. | ReferencePoseSequence, DanceRoutine | FR-11, FR-14 |
| **BR-07** | A ReferenceVideo is at most 3 min long `[A]`. | ReferenceVideo | FR-57, NFR-51 |
| **BR-08** | A ReferenceVideo shows **exactly one dancer**. Couple dances are practised one role at a time (leader or follower steps), with a video of that role only (decision E14). | ReferenceVideo | FR-06 |
| **BR-09** | **Side mapping.** By default the Learner imitates the reference dancer like a mirror: the Learner's left side is compared with the reference dancer's right side. The Learner can switch to same-side comparison. | Keypoint (`side`), Comparison | FR-58, FR-59 |

Further structural constraints are shown in the diagram: a Dance Routine has exactly one ReferenceVideo and one ReferencePoseSequence (composition, deleted together, `FR-19`); a Comparison always refers to one LearnerPose and one ReferencePose; a PracticeSession has at most one Section, and only in Section Loop mode.

## 4. Revision Notes

- Terminology decisions E1a–E1e (Learner, Dance Routine, ReferencePoseSequence, ReferencePose, learning mode) and E3 (no timing deviation) are applied. See the decision log in [`../traceability/traceability-matrix.md`](../traceability/traceability-matrix.md).
- Added after the requirements and the validation survey: `Camera`/`CameraFrame` definitions, `Keypoint.side` and `confidence`, `Deviation.severity`, `PracticeSession.learningMode` and `mirrored`, the class `Section` (decision E13), the association PracticeSession–Comparison, and the business rules `BR-01`–`BR-09`.
