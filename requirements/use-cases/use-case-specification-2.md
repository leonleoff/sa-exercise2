# Use Case Specification 2: Practice Dance Routine Step-by-Step (`UC5`)

| Field | Value |
| :--- | :--- |
| **Use Case ID** | `UC5` |
| **Name** | Practice Dance Routine Step-by-Step |
| **Primary Actor** | Learner |
| **Secondary Actor** | Webcam (provides the camera frames) |
| **Goal** | Learn a Dance Routine by matching its ReferencePoses one after another with live visual guidance (`G2.2`, `G2.3`, `G3.1`). |
| **Trigger** | The Learner starts a practice session in the learning mode *Pose-by-Pose* after selecting a Dance Routine (`UC3`). |
| **Related Use Cases** | Requires `UC3` and `UC4`; «include» `UC6` Receive Real-Time Pose Feedback; extended by `UC8` Control Practice Playback. `UC10` is the alternative learning mode. |
| **Related Requirements** | FR-25, FR-27 – FR-38, FR-46 – FR-51, FR-55, FR-56, FR-58 – FR-60, FR-67; BR-02 – BR-05, BR-09; NFR-01 – NFR-06, NFR-10, NFR-20 – NFR-26, NFR-35 |

## Preconditions

1. A Dance Routine was selected (`UC3`).
2. Calibration (`UC4`) was passed, or the Learner confirmed the warning to start without calibration (FR-25).
3. The learning mode *Pose-by-Pose* is selected (FR-55, FR-56).

## Main Success Scenario

1. The System starts the practice session at the first ReferencePose (FR-38) and captures frames from the selected camera (FR-27).
2. The System shows the live camera view, mirrored by default (FR-58), with the Learner's skeleton (FR-31), the Active ReferencePose with the matching ReferenceVideo frame next to it (FR-32), and the progress (FR-35).
3. For each frame, the System extracts, smooths and normalizes the LearnerPose (FR-28, FR-29) and runs `UC6` Receive Real-Time Pose Feedback.
4. The Learner moves into the Active ReferencePose, using the feedback to correct the position.
5. When the LearnerPose has matched the Active ReferencePose for the hold duration (FR-34, BR-02, BR-03), the System confirms the match and shows the next ReferencePose in chronological order (FR-33).
6. Steps 3–5 repeat until the last ReferencePose is matched.
7. The System shows a completion message and offers to repeat the practice or to return to the Dance Routine selection (FR-36).

## Alternative Flows

- **3a. Control practice (`UC8`), any time during steps 3–6:** The Learner pauses or resumes (FR-46, FR-51), repeats the Active ReferencePose (FR-47), jumps to the previous or next ReferencePose (FR-48, BR-04) or restarts from the first ReferencePose (FR-49), using the keyboard or a presenter remote (FR-67). The use case continues at step 3.
- **3b. End early:** The Learner ends the practice session (FR-50). The System stops tracking, releases the camera and returns to the Dance Routine selection.
- **2a. Same-side comparison:** The Learner switches the side mapping from mirrored to same-side (FR-59, BR-09). The use case continues at step 3.

## Exception Flows

- **3c. Tracking lost / Learner out of frame:** No pose or only low-confidence landmarks are detected. The System shows a tracking hint and suspends comparison and progression (FR-37, NFR-22). Short gaps do not reset the progress (NFR-23). When the Learner is fully visible again, the use case continues at step 3 (NFR-24).
- **3d. Camera disconnected:** The camera stops delivering frames. The System pauses the session, keeps the progress, informs the Learner (FR-60, NFR-26) and offers to reconnect the camera (continue at step 3) or to end the session (as in 3b).

## Postconditions

- **Success (best case):** All ReferencePoses of the Dance Routine were matched in order, the completion message is shown, and the camera is released when the Learner leaves the practice screen. No camera image was stored or sent (FR-52, FR-53).
- **Early end or interruption (worst case):** The session is ended without crash, the camera is released, the stored Dance Routine is unchanged, and no camera image was stored or sent.
