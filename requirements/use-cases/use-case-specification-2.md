# Use Case Specification 2: Practice Routine Step-by-Step (`UC5`)

- **Use Case ID:** `UC5`
- **Primary Actor:** Learner
- **Secondary Actor:** None *(note: verify whether Camera/Webcam should be listed or omitted)*
- **Goal:** Learn a dance routine by matching its extracted poses in chronological order using visual guidance.
- **Trigger:** The Learner starts a practice session after selecting a dance routine.

## Preconditions

- At least one preprocessed dance routine exists (`UC1`, `UC2`) and was selected (`UC3`).
- Camera setup is operational and calibrated so that the Learner's full body is visible (`UC4`).

## Main Success Scenario

1. The Learner starts the practice session for the selected routine.
2. System activates the webcam stream, overlays the live skeleton on one side of the screen, and displays the reference video on the other side.
3. The current target pose is shown in chronological order.
4. Learner moves into position to imitate the target pose.
5. System invokes `UC6` (Receive Real-Time Pose Feedback) to evaluate the skeleton and display visual feedback.
6. If the Learner's pose matches the target pose with sufficient similarity, the System visually confirms the match and advances to the next pose in chronological order.
7. Repeat Steps 3–6 until the final pose of the routine is completed.
8. System shows "routine is complete" and ends the session.

## Alternative Flows

- **Control Practice Playback:** During Steps 3–6, the Learner can trigger `UC8` (Control Practice Playback) to repeat the current pose, skip to the next/previous pose, or pause.
- **Exit Early:** The Learner can exit practice mode at any time. The System stops tracking, stops the camera stream, and returns to the routine selection menu.

## Exception Flows

- **Webcam Disconnected:** The camera stream suddenly stops. The System pauses practice and shows a notice to the Learner.
- **Learner Out of Frame:** The Learner's full body leaves the camera view. The System suspends progression/comparison and prompts the Learner to step back into frame.

## Postconditions

- *TODO: Specify best-case and worst-case postconditions (e.g., routine completed or session exited cleanly with camera stream released).*
