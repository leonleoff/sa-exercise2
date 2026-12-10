# Use Case Specification 1: Import Reference Dance Video (`UC1`)

- **Use Case ID:** `UC1`
- **Primary Actor:** Learner
- **Secondary Actor:** External Video Platform (if importing via URL)
- **Goal:** Add a new reference dance video and create a Dance Routine from it for practice.
- **Trigger:** Learner clicks on adding a new Dance Routine.

## Preconditions

- The Dance Teacher application is running.
- Enough local storage is available (if importing via URL).
- Internet connection is available (if importing via URL).

## Main Success Scenario

1. Learner opens the import view and chooses either local or remote import.
2. System loads the video into the application.
3. System invokes `UC2` (Extract Reference Poses), which detects the skeleton and extracts the ReferencePoses in chronological order.
4. System stores the new Dance Routine (the reference video with its chronologically ordered ReferencePoses).
5. System confirms the successful import and displays the Dance Routine in the library.

## Alternative Flows

- **Cancel Import:** At any time before Step 5, the Learner can cancel the import. The System stops loading or pose extraction and deletes temporary data.

## Exception Flows

- **Invalid URL or Unsupported Format:** The System displays an error message.
- **No Single Dancer Detected:** The System detects no person (or multiple persons), stops extraction, and informs the Learner about the problem.
- **Pose Extraction Failed:** The System discards partial results and notifies the Learner.

## Postconditions

- **Best case:** The Dance Routine (reference video and its chronologically ordered ReferencePoses) is stored and available for selection.
- **Worst case:** No Dance Routine is added to the library; system state remains unchanged.
