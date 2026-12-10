# Use Case Specification 1: Import Reference Dance Video (`UC1`)

- **Use Case ID:** `UC1`
- **Primary Actor:** Learner
- **Secondary Actor:** External Video Platform (if importing via URL)
- **Goal:** Add a new reference dance video and prepare pose sequences for practice.
- **Trigger:** Learner clicks on adding a new dance routine.

## Preconditions

- The Dance Teacher application is running.
- Enough local storage is available (if importing via URL).
- Internet connection is available (if importing via URL).

## Main Success Scenario

1. Learner opens the import view and chooses either local or remote import.
2. System loads the video into the application.
3. System invokes `UC2` (Extract Reference Poses), which detects the skeleton and extracts key poses in chronological order.
4. System stores the reference video with its chronologically ordered pose sequence.
5. System confirms the successful import and displays the routine in the library.

## Alternative Flows

- **Cancel Import:** At any time before Step 5, the Learner can cancel the import. The System stops loading or pose extraction and deletes temporary data.

## Exception Flows

- **Invalid URL or Unsupported Format:** The System displays an error message.
- **No Single Dancer Detected:** The System detects no person (or multiple persons), stops extraction, and informs the Learner about the problem.
- **Pose Extraction Failed:** The System discards partial results and notifies the Learner.

## Postconditions

- **Best case:** The reference video and its extracted chronological pose sequence are stored and available for selection.
- **Worst case:** No routine is added to the library; system state remains unchanged.
