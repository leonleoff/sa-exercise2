# Use Case Diagram (Dance Teacher)

## 1. Overview & Model Files

This document summarizes the UML use case diagram and the main use cases of **Dance Teacher**.

- **Visual Diagram Export:** [`use-case-diagram.pdf`](use-case-diagram.pdf) (raster image: [`use-case-diagram.png`](use-case-diagram.png))
- **Editable Source File:** *TODO: Add editable diagram source file (e.g., `.puml` or `.drawio`) alongside the exported PDF.*

![Use Case Diagram](use-case-diagram.png)

> **Open Design Notes:**
> - Maybe remove the real-time aspect?
> - Maybe change the pausing due to HCI problems?
> - Rename actor `User` to `Learner` in the diagram for consistency with the domain and goal models (see `OI-05` in [`../requirements/functional.md`](../requirements/functional.md)).
> - Detailed textual specifications planned for: Import (`UC1`), Practice (`UC5`), Receive Feedback (`UC6`).

## 2. Use Cases Overview

### UC1: Import Reference Dance Video
User provides a video URL (or uploads a local video file) to add a dance routine.  
→ Detailed specification: [`../use-cases/use-case-specification-1.md`](../use-cases/use-case-specification-1.md)

### UC2: Extract Reference Poses
System processes the reference video and extracts key poses/skeletons in chronological order. *(Included by `UC1`.)*

### UC3: Select Dance
The user chooses a preprocessed dance to start practising.

### UC4: Calibrate Camera Setup
Basic webcam and model setup and validation checks.

### UC5: Practice Routine Step-by-Step
User follows the extracted poses chronologically with the reference video on one side and live skeleton overlay on the other side.  
→ Detailed specification: [`../use-cases/use-case-specification-2.md`](../use-cases/use-case-specification-2.md)

### UC6: Receive Real-Time Pose Feedback
The system compares the user's pose with the target pose and provides feedback (e.g. similarity) with colors and maybe text. *(Included by `UC5`.)*  
→ Detailed specification: [`../use-cases/use-case-specification-3.md`](../use-cases/use-case-specification-3.md) *(TODO)*

### UC7: Receive Timing Feedback
*(Not sure if we implement it.)* The system compares the beat from the user's dance with the beat in the target video and provides visual feedback. *(Extends `UC5`.)*

### UC8: Control Practice Playback
The user can control the practice session (e.g. pausing, repeating, skipping). *(Extends `UC5`.)*
