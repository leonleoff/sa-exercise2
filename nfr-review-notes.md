# NFR review: what was changed and what was not

Answers to the review comments on `non-functional ver4.md`. Version 4 has been merged into `requirements/requirements/non-functional.md`; the separate `ver4` file is deleted.

| Comment | Status |
| :--- | :--- |
| NFR-15: rename "key pose" to "reference pose" | **Done.** "Key pose" is replaced by "ReferencePose" everywhere, including the rule `BR-01`, which is now called the "ReferencePose rule". "Key pose" only remains in the glossary as a short explanation of what a ReferencePose is. |
| NFR-29: leave out "unreadable URL" | **Already done.** URL import was removed in decision E2. |
| NFR-36: more of a functional requirement | **Done.** It is now `FR-67` (keyboard shortcuts and presenter remote). `NFR-36` is withdrawn because IDs are never reused. |
| NFR-37: leave out the URL sentence | **Already done** (decision E2). |
| NFR-41: adjust the verification, no dummy mode is specified | **Done.** It is now verified with the Section Loop mode (`FR-61` – `FR-65`), which is the specified second learning mode. |
| Move other NFRs that sound functional | **Not done, on purpose.** See below. |

## Why no other NFRs were moved

We checked every NFR. Some sound functional, but each one is either a quality criterion that makes an FR measurable, or the behaviour is already in `functional.md`. Moving them would duplicate the FR or lose the measurable criterion.

| NFR | Why it stays an NFR |
| :--- | :--- |
| NFR-02 (newest frame, no growing queue) | Performance (time behaviour): it limits *how fast* feedback follows the camera. The behaviour itself is FR-43. |
| NFR-08, NFR-10, NFR-11, NFR-14 (progress updates, control actions, calibration result, list display) | Response times. The functions are FR-12, FR-46 – FR-50, FR-22 and FR-16. |
| NFR-21 (excluded landmarks give 0 corrections) | Already described in FR-44. NFR-21 is the robustness test for it. |
| NFR-23, NFR-24 (short tracking gaps, recovery time) | Tolerances and times for FR-37, i.e. reliability. |
| NFR-26 (camera disconnect reported within 2 s) | The behaviour is FR-60; NFR-26 only adds the time limit. |
| NFR-27, NFR-28 (atomic storage, reload after restart) | Reliability (recoverability). FR-13 – FR-15 describe the functions. |
| NFR-34 (deviation levels without colour) | Already in FR-40 (second cue). NFR-34 is the accessibility check with a colour-blindness simulator. |
| NFR-38 – NFR-40 (works offline, no stored frames, complete deletion) | Already in FR-52, FR-53 and FR-19. The NFRs are the security and privacy checks for them. |
| NFR-47 (all assumed values in one configuration file) | Maintainability: the Learner never sees this. |
| NFR-53 (installer) | Portability (installability). |
