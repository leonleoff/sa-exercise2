# Use Case Diagram (Dance Teacher)

## 1. Overview & Model Files

This document summarizes the UML use case diagram and the main use cases of **Dance Teacher**.

- **Visual Diagram Export:** [`use-case-diagram.pdf`](use-case-diagram.pdf) (raster image: [`use-case-diagram.png`](use-case-diagram.png))
- **Editable Source File:** *TODO: Add editable diagram source file (e.g., `.puml` or `.drawio`) alongside the exported PDF.*

![Use Case Diagram](use-case-diagram.png)

> **Open Design Notes:**
> - Remove the actor `Video Platform?` from the diagram: import by URL is out of scope (decision E2).
> - Remove `UC7: Receive Timing Feedback` from the diagram (decision E3).
> - Maybe remove the real-time aspect?
> - Maybe change the pausing due to HCI problems?
> - Rename actor `User` to `Learner` and update the use case names `UC3`/`UC5` in the diagram (terminology decisions E1a/E1b, see `OI-05` in [`../requirements/functional.md`](../requirements/functional.md)).
> - Detailed textual specifications planned for: Import (`UC1`), Practice (`UC5`), Receive Feedback (`UC6`).

## 2. Use Cases Overview

### UC1: Import Reference Dance Video
Learner selects a local video file to add a Dance Routine.  
→ Detailed specification: [`../use-cases/use-case-specification-1.md`](../use-cases/use-case-specification-1.md)

### UC2: Extract Reference Poses
System processes the reference video and extracts the ReferencePoses in chronological order. *(Included by `UC1`.)*

### UC3: Select Dance Routine
The Learner chooses a stored Dance Routine to start practising.

### UC4: Calibrate Camera Setup
Basic webcam and model setup and validation checks.

### UC5: Practice Dance Routine Step-by-Step
Learner follows the ReferencePoses chronologically with the reference video on one side and live skeleton overlay on the other side.  
→ Detailed specification: [`../use-cases/use-case-specification-2.md`](../use-cases/use-case-specification-2.md)

### UC6: Receive Real-Time Pose Feedback
The system compares the LearnerPose with the active ReferencePose and provides feedback (e.g. similarity) with colors and maybe text. *(Included by `UC5`.)*  
→ Detailed specification: [`../use-cases/use-case-specification-3.md`](../use-cases/use-case-specification-3.md) *(TODO)*

### UC7: Receive Timing Feedback (removed)
*Removed (decision E3):* comparing the Learner's rhythm with the ReferenceVideo does not fit Pose-by-Pose progression, where the Learner holds each pose until it is matched. Kept as future work.

### UC8: Control Practice Playback
The Learner can control the practice session (e.g. pausing, repeating, skipping). *(Extends `UC5`.)*
