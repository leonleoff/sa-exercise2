# Use Case Specification 1: Import Reference Dance Video (`UC1`)

| Field | Value |
| :--- | :--- |
| **Use Case ID** | `UC1` |
| **Name** | Import Reference Dance Video |
| **Primary Actor** | Learner |
| **Secondary Actor** | None |
| **Goal** | Add a new Dance Routine from a local ReferenceVideo with one dancer, so that it can be practised (`G2.1`, `G4`). |
| **Trigger** | The Learner chooses to add a new Dance Routine in the Dance Routine list (`UC3`). |
| **Related Use Cases** | «include» `UC2` Extract Reference Poses; the new Dance Routine is then available in `UC3`. |
| **Related Requirements** | FR-01, FR-02, FR-04 – FR-15, FR-57; BR-01, BR-06 – BR-08; NFR-07 – NFR-09, NFR-27, NFR-29, NFR-51 |

## Preconditions

1. The Dance Teacher application is running.
2. Enough local storage is available for the ReferenceVideo and the ReferencePoseSequence.

## Main Success Scenario

1. The Learner opens the import view and selects a local video file (FR-01).
2. The Learner enters a name for the Dance Routine or keeps the file name as default (FR-04).
3. The System checks that the file is readable, has a supported format, contains a video stream (FR-02, FR-05) and is not longer than 3 min (FR-57, BR-07).
4. The System checks sampled frames for exactly one person (FR-06, BR-08).
5. The System stores the ReferenceVideo locally (FR-07) and starts `UC2` Extract Reference Poses (FR-08).
6. `UC2`: The System estimates the body pose in the frames (FR-09), detects the ReferencePoses according to the ReferencePose rule (FR-10, BR-01), orders them by timestamp (FR-11) and shows the progress (FR-12).
7. The System checks that at least 2 ReferencePoses were found (FR-14, BR-06) and stores the Dance Routine with name, ReferenceVideo and ReferencePoseSequence (FR-15).
8. The System confirms the import and shows the new Dance Routine in the list (FR-16).

## Alternative Flows

- **2a. Name already exists:** The System asks the Learner for a different name and does not overwrite the existing Dance Routine (FR-04). Continue with step 3.
- **4a. No person or more than one person detected:** The System warns the Learner that the ReferenceVideo should show exactly one dancer (FR-06).
  1. The Learner cancels the import: the use case ends as in *Cancel Import*.
  2. The Learner continues anyway: continue with step 5.
- **Cancel Import (any time before step 8):** The Learner cancels the import or the extraction (FR-13). The System stops loading or extraction and deletes the stored ReferenceVideo and all temporary data. No Dance Routine is stored (NFR-27).

## Exception Flows

- **3a. Unreadable file, unsupported format or no video stream:** The System rejects the import and shows an error message naming the cause (FR-05). The use case ends.
- **3b. Video longer than 3 min:** The System rejects the import and names the maximum duration in the error message (FR-57). The use case ends.
- **7a. Fewer than 2 ReferencePoses or extraction error:** The System discards all partial results, does not store the Dance Routine and informs the Learner of the reason (FR-14). The use case ends.

## Postconditions

- **Success (best case):** The Dance Routine (name, ReferenceVideo and ReferencePoseSequence with at least 2 ordered ReferencePoses) is stored locally and can be selected in `UC3` without a new extraction.
- **Failure or cancellation (worst case):** No Dance Routine and no partial ReferencePoseSequence is stored; the list of Dance Routines is unchanged.
