# Use Case Diagram (Dance Teacher)

## 1. Overview & Model Files

This document summarizes the UML use case diagram and the use cases of **Dance Teacher**.

- **Editable Source File:** [`use-case-diagram.drawio`](use-case-diagram.drawio) (draw.io)
- **Visual Diagram Export:** [`use-case-diagram.pdf`](use-case-diagram.pdf) (raster image: [`use-case-diagram.png`](use-case-diagram.png))

![Use Case Diagram](use-case-diagram.png)

**Actors**

| Actor | Type | Description |
| :--- | :--- | :--- |
| **Learner** | Primary | Person practising alone in front of the laptop (`SH-03`). Starts all use cases. |
| **Webcam** | Secondary (device) | The one camera that delivers the frames of the Learner in `UC4`, `UC5` and `UC10`. |

**System boundary:** the Dance Teacher desktop application on one laptop. There is no network actor: videos are imported from local files only (decision E2).

**Detailed specifications** exist for the three main use cases `UC1`, `UC5` and `UC6` (see section 2). They cover the whole path from a video to corrective feedback.

## 2. Use Cases Overview

| ID | Use Case | Relation | Goal | Requirements |
| :--- | :--- | :--- | :--- | :--- |
| `UC1` | Import Reference Dance Video | Learner; «include» `UC2` | `G2.1`, `G4` | FR-01 – FR-08, FR-57 |
| `UC2` | Extract Reference Poses | included by `UC1` | `G2.1` | FR-08 – FR-15 |
| `UC3` | Select Dance Routine | Learner | `G3` | FR-16 – FR-18 |
| `UC4` | Calibrate Camera Setup | Learner, Webcam | `G2.4` | FR-20 – FR-26, FR-58, FR-66 |
| `UC5` | Practice Dance Routine Step-by-Step | Learner, Webcam; «include» `UC6` | `G2.2`, `G3.1` | FR-27 – FR-38, FR-59, FR-60 |
| `UC6` | Receive Real-Time Pose Feedback | included by `UC5` | `G2.3` | FR-39 – FR-44 |
| ~~`UC7`~~ | ~~Receive Timing Feedback~~ | removed (decision E3) | – | – |
| `UC8` | Control Practice Playback | «extend» `UC5` | `G5` | FR-46 – FR-51, FR-67 |
| `UC9` | Delete Dance Routine | Learner | `G4` | FR-19 |
| `UC10` | Practice Section in Loop | Learner, Webcam | `G3.2` | FR-56, FR-61 – FR-65 |

### UC1: Import Reference Dance Video
The Learner selects a local video file with one dancer and names the new Dance Routine. The System checks the file and starts the extraction (`UC2`).
→ Detailed specification: [`../use-cases/use-case-specification-1.md`](../use-cases/use-case-specification-1.md)

### UC2: Extract Reference Poses
The System detects the ReferencePoses in the ReferenceVideo (ReferencePose rule `BR-01`) and stores them as the ordered ReferencePoseSequence of the Dance Routine. *(Included by `UC1`.)*

### UC3: Select Dance Routine
The Learner chooses a stored Dance Routine to start practising. If none exists, the System offers the import (`UC1`).

### UC4: Calibrate Camera Setup
The Learner selects the camera and stands in front of it. The System checks that the camera works, the pose model is loaded and the full body is visible, and gives hints if not.

### UC5: Practice Dance Routine Step-by-Step
Learning mode *Pose-by-Pose* (default). The Learner matches the ReferencePoses one after another; the System advances after a held match.
→ Detailed specification: [`../use-cases/use-case-specification-2.md`](../use-cases/use-case-specification-2.md)

### UC6: Receive Real-Time Pose Feedback
The System compares the LearnerPose with the Active ReferencePose and shows the similarity, the deviating body parts (colour and a second cue) and text hints. *(Included by `UC5`.)*
→ Detailed specification: [`../use-cases/use-case-specification-3.md`](../use-cases/use-case-specification-3.md)

### UC7: Receive Timing Feedback (removed)
*Removed (decision E3):* comparing the Learner's rhythm with the ReferenceVideo does not fit Pose-by-Pose progression, where the Learner holds each pose until it is matched. Kept as future work; the ID is not reused.

### UC8: Control Practice Playback
The Learner pauses, resumes, repeats, skips, restarts or ends the practice, also with the keyboard or a presenter remote. *(Extends `UC5`.)*

### UC9: Delete Dance Routine
The Learner deletes a stored Dance Routine. The System removes its ReferenceVideo and ReferencePoseSequence.

### UC10: Practice Section in Loop
Learning mode *Section Loop* (decision E13). The Learner selects a section of the Dance Routine and a playback speed. The System plays the section of the ReferenceVideo in a loop while the Learner dances along with the skeleton overlay, and shows after each round which ReferencePoses were matched and which body part deviated most. Between rounds the Learner repeats, changes the section or speed, or ends the practice.

## 3. Revision Notes

- Actor "User" renamed to **Learner** (decision E1a); use case names use "Dance Routine" (E1b).
- Actor "Video Platform" removed: import by URL is out of scope (decision E2).
- `UC7` Receive Timing Feedback removed (decision E3).
- `UC9` Delete Dance Routine added: `FR-19` had no use case.
- `UC10` Practice Section in Loop added as second learning mode after the validation survey (decision E13).
- Secondary actor **Webcam** added for the use cases that need camera frames.
- The diagram was redrawn in draw.io so that an editable source is included.
