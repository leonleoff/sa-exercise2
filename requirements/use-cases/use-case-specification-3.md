# Use Case Specification 3: Receive Real-Time Pose Feedback (`UC6`)

| Field | Value |
| :--- | :--- |
| **Use Case ID** | `UC6` |
| **Name** | Receive Real-Time Pose Feedback |
| **Primary Actor** | Learner |
| **Secondary Actor** | None |
| **Goal** | Show the Learner immediately and reliably how close the current pose is to the Active ReferencePose and which body parts to correct, so that the Learner can correct the pose without an instructor (`G2`, `G2.3`, `QG1`, `QG2`). |
| **Trigger** | Included by `UC5`: runs for every processed camera frame while a practice session is running. |
| **Related Use Cases** | Included by `UC5` Practice Dance Routine Step-by-Step. |
| **Related Requirements** | FR-39 – FR-44, FR-59; BR-02, BR-05, BR-09; NFR-01 – NFR-05, NFR-16 – NFR-18, NFR-20 – NFR-22, NFR-31, NFR-34, NFR-35 |

## Preconditions

1. A practice session (`UC5`) is running and has an Active ReferencePose.
2. A normalized LearnerPose was extracted from the most recent camera frame (FR-28 – FR-30).

## Main Success Scenario

1. The System uses the most recent camera frame; older frames that were not processed in time are dropped (NFR-02).
2. The System checks the confidence of the landmarks needed for the comparison against the visibility threshold (BR-05).
3. The System compares the LearnerPose with the Active ReferencePose, using the mirrored side mapping by default (FR-59, BR-09), and computes the similarity score (FR-39).
4. For each body part whose position deviates more than the tolerance of the ReferencePose, the System determines the deviation and rates it as small or large.
5. The System decides whether the pose is matched, using the match threshold (FR-42, BR-02), and passes the result to `UC5`.
6. The System updates the display (FR-43):
   - the similarity score as a percentage (FR-39),
   - the deviation level of each body part in the skeleton overlay, by colour and by a second cue that does not rely on colour (FR-40, NFR-34),
   - a short text hint for each deviating body part, e.g. "Left elbow does not match" (FR-41), readable from 2 m (NFR-35).

## Alternative Flows

- **5a. Pose matched:** The similarity score is at or above the match threshold. The System shows a match confirmation and the progress of the hold duration instead of corrective hints; `UC5` decides when to advance (FR-34).
- **2a. Single body parts not visible:** Some landmarks are below the visibility threshold, but the body is still tracked. The System excludes these body parts from the score and shows no correction for them (FR-44, NFR-21). The use case continues at step 3.

## Exception Flows

- **2b. Full body not visible / tracking lost:** No pose is detected or the landmarks required for the comparison are below the visibility threshold. The System does not compare, shows no corrective feedback and shows a tracking hint (e.g. "Step back into the frame") instead (FR-37, FR-44, NFR-22).

## Postconditions

- **Success (best case):** Feedback based on the most recent frame is shown (similarity, corrections or match confirmation), and `UC5` knows whether the pose is matched.
- **Low visibility (worst case):** No corrective feedback is shown for body parts that are not reliably tracked; the Learner sees a tracking hint and receives no misleading corrections.
