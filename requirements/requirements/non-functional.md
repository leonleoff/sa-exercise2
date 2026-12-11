# Non-Functional Requirements (`Dance Teacher`)

## 1. Overview

This document lists the non-functional requirements (NFR) of **Dance Teacher** according to **IEEE Std. 830-1998** (clauses 4.3, 5.2.4, 5.3.3, 5.3.6) and the quality model **ISO/IEC 25010**. It is derived from:

* the functional requirements `FR-01` – `FR-66` ([`functional.md`](functional.md))
* the quality goals of the goal model: `QG1` Fast Feedback, `QG2` Robustness Against Tracking Noise, `QG3` Easy Extensibility, `QG4` Privacy & Local Data Control, `QG5` Easy to Use While Dancing
* the architectural tasks `T2` (decouple camera and pose estimation behind own interfaces) and `T3` (make learning modes pluggable)
* the stakeholder concerns and the validation survey (see [`../validation/verification-validation-report.md`](../validation/verification-validation-report.md))

### 1.1 Conventions

* **ID:** `NFR-xx`, unique and stable. IDs are never reused; withdrawn requirements stay in the list.
* **Requirement:** "The system shall …" with exactly **one measurable criterion** (IEEE 830, 4.3.7: each requirement is expressed separately). A requirement contains several values only if they are two sides of one measurement (for example recall and false-accept rate of one test).
* **Context:** The operating context in which the criterion applies (section 1.3).
* **Verification:** `T` = Test, `D` = Demonstration, `I` = Inspection, followed by the concrete approach.
* **Priority** (IEEE 830, 4.3.5.2): **E** essential, **C** conditional, **O** optional.
* **Trace:** Backward traceability to `FR-xx`, goals and quality goals.
* **All numeric thresholds are assumptions `[A]`** and are calibrated in the pose-estimation prototype (IEEE 830, 4.3.3.1). Real-time behaviour is specified without estimated millisecond or fps values (decision E4, see 2.1).

### 1.2 Selection of ISO/IEC 25010 quality characteristics

We use the eight product quality characteristics of ISO/IEC 25010:2011. The team rated each characteristic by how strongly the quality goals and stakeholder concerns depend on it.

| Characteristic | Selected | Relevance | Justification | NFRs |
| :---- | :---: | :---: | :---- | :---- |
| **Performance efficiency** | yes | high | Feedback is only useful while the Learner still holds the pose (`QG1`). The system runs on an ordinary laptop CPU together with the camera and the GUI. | 2.1 |
| **Functional suitability** (correctness) | yes | high | Wrong ReferencePoses, wrong match decisions or a wrong body part in the hint teach the Learner the wrong movement (`QG2`, concern of `SH-04`). | 2.2 |
| **Reliability** | yes | high | Webcam tracking is noisy (occlusion, lighting, jitter). Noise must not produce false corrections, and a session must not lose progress or data (`QG2`). | 2.3 |
| **Usability** | yes | high | The Learner stands about 2 m from the screen, cannot use the mouse while dancing, may be colour-blind and uses the app without instruction. The survey shows that setup must be quick (`QG5`). | 2.4 |
| **Security** (confidentiality) | yes | medium | Camera images of people at home are personal data (`RS-06`). In the survey, 20 of 30 respondents rated "the camera image never leaves my computer" as important (4 or 5 of 5) (`QG4`). There are no accounts and no network, so authentication is not relevant. | 2.5 |
| **Maintainability** | yes | medium | Further learning modes and other pose-estimation libraries must be addable without changing the core (`QG3`, `T2`, `T3`). | 2.6 |
| **Portability** | yes | medium | The team and the survey respondents use Windows, macOS and Linux laptops and different webcams. | 2.7 |
| **Compatibility** | partly | low | Only co-existence matters: the system must use a standard webcam while other applications are installed. There is no data exchange with other systems (no network, decision E2), so interoperability is not relevant. | 2.7 (NFR-50) |

**Not selected:** ISO/IEC 25010:2023 adds *Safety*. We do not specify safety requirements because the system has no actuators and does not change the physical risk of dancing; clearing the practice area is the Learner's responsibility (assumption `A5` in the V&V report).

### 1.3 Operating contexts

| Context | Description |
| :---- | :---- |
| **OC-1** | Default use. One laptop (CPU only; the reference laptop is fixed in the prototype), built-in webcam 720p at 30 fps, fixed camera, one Learner with full body visible at about 2 m, normal indoor lighting, Dance Routine of at most 3 min. |
| **OC-2** | Reproducible test. Recorded videos of at least 3 persons performing at least 3 Dance Routines each, replayed instead of the live camera. Annotators mark the ReferencePoses following the ReferencePose rule `BR-01` (moments where the dancer briefly holds a pose) and label deviating joints. Optional noise injection (jitter, dropped landmarks). |

---

## 2. Non-Functional Requirements

### 2.1 Performance efficiency (`QG1`)

> **Note (decision E4):** Real-time feedback is kept. The processing speed of the pose model on the reference laptop is not known yet, so `NFR-01` – `NFR-05` define real-time from the Learner's view (usability test) and by observable behaviour (no frame backlog, no missed poses) instead of estimated millisecond or fps values. Technical targets can be added after the prototype.

| ID | Requirement | Context | Verification | Prio | Trace |
| :---- | :---- | :---- | :---- | :---: | :---- |
| **NFR-01** | The skeleton overlay including similarity and deviation colours shall follow the Learner's movement without noticeable delay: at least 80 % of at least 5 test participants shall rate the delay as not noticeable. | OC-1, 10 min practice session | **T:** Usability test with a rating question after the session. | E | FR-27 – FR-31, FR-39, FR-40, FR-43, QG1 |
| **NFR-02** | Displayed feedback shall always be computed from the most recent camera frame: if processing falls behind, older frames shall be dropped and the frame queue shall not grow (0 cases of a growing queue). | OC-1, 10 min run | **T:** Log the queue length and the frame used for every displayed feedback. | E | FR-43, QG1 |
| **NFR-03** | After the hold duration (FR-34) has elapsed, the next ReferencePose shall appear without a noticeable pause: at least 80 % of at least 5 test participants shall rate the transition as immediate. The hold duration itself is not counted. | OC-1 | **T:** Usability test with a rating question after the session. | E | FR-32 – FR-34, QG1 |
| **NFR-04** | The skeleton overlay shall move smoothly without visible stutter: at least 80 % of at least 5 test participants shall rate the overlay as smooth. | OC-1, 10 min practice session | **T:** Usability test with a rating question after the session. | E | FR-27, FR-28, FR-43, QG1 |
| **NFR-05** | Processing shall keep up with the camera so that no held ReferencePose is missed because of slow processing: for the same annotated recordings, live-speed replay and frame-by-frame offline processing shall give the same match result for 100 % of held ReferencePoses. | OC-2 | **T:** Replay the recordings at camera speed and offline; compare the match results. | E | FR-27, FR-28, FR-34, FR-43, QG1 |
| **NFR-06** | The processed frame rate in the last minute of a 10 min session shall be at least 90 % of the rate in the first minute (no thermal slow-down). 10 min corresponds to about 3 repetitions of a 3 min Dance Routine. | OC-1, 10 min run | **T:** Compare the mean frame rate of minute 1 and minute 10. | C | FR-27, FR-43, QG1 |
| **NFR-07** | The extraction of ReferencePoses shall take at most 2 times the video duration (at most 6 min for a 3 min video, 1080p, 30 fps). | OC-1, once per video | **T:** Timed runs with 3 reference videos. | C | FR-08 – FR-10, FR-15 |
| **NFR-08** | During extraction the progress display shall update at least once per second. | OC-1 | **T:** Log update timestamps during 3 extractions. | C | FR-12 |
| **NFR-09** | A cancellation of the extraction shall take effect within 2 s. | OC-1 | **T:** 10 cancellations at random points; measure the delay. | C | FR-13 |
| **NFR-10** | Control actions (pause, resume, repeat, previous/next pose, restart, end) shall take effect within 200 ms. | OC-1 | **T:** Instrumented timestamps for 20 repetitions per action. | C | FR-46 – FR-50 |
| **NFR-11** | The camera calibration result (visibility check) shall be shown within 1 s after a frame is available. | OC-1 | **T:** Timestamps from the first frame to the displayed result, 10 runs. | C | FR-22 |
| **NFR-12** | The application shall be ready (pose model loaded) within 15 s after start. | OC-1 | **T:** Stopwatch, 5 cold starts. | C | FR-24 |
| **NFR-13** | During practice the application shall use at most 4 GB RAM and at most 80 % average CPU load. | OC-1 | **T:** Resource monitor during a 10 min session. | C | FR-27 – FR-31 |
| **NFR-14** | A library of 20 Dance Routines shall be listed within 1 s. | OC-1 | **T:** Stopwatch with 20 stored Dance Routines. | C | FR-16 |

### 2.2 Functional suitability: correctness of results (`QG2`)

| ID | Requirement | Context | Verification | Prio | Trace |
| :---- | :---- | :---- | :---- | :---: | :---- |
| **NFR-15** | ReferencePoses detected by the ReferencePose rule (`BR-01`) shall agree with human-annotated ReferencePoses (timestamp tolerance 0.3 s) with an F1 score of at least 0.8. | OC-2, reference videos with one dancer | **T:** Compare detected and annotated key poses on 5 reference videos. | E | FR-10, FR-11 |
| **NFR-16** | At the default match threshold (FR-42), correctly performed ReferencePoses shall be recognised as matched in at least 90 % of cases, and wrong poses (one joint deviating by at least 20°) shall be wrongly accepted in at most 5 % of cases. | OC-2 | **T:** Replay annotated recordings; compute recall and false-accept rate. | E | FR-34, FR-39, FR-42, QG2 |
| **NFR-17** | The similarity score shall change by at most 5 percentage points when the Learner stands 0.5 m closer or farther or has a body height between 150 and 200 cm (normalisation). | OC-2 with variant recordings | **T:** Compare scores for variant recordings of the same pose. | E | FR-29, FR-30, QG2 |
| **NFR-18** | The body part shown as deviating (colour, textual hint) shall be the actually deviating joint in at least 85 % of cases for deviations of at least 20°. | OC-2, real and synthetic deviations | **T:** Compare the reported body part with the annotated one. | C | FR-40, FR-41, FR-59 |
| ~~NFR-19~~ | *Withdrawn (decision E3): timing feedback (`FR-45`) is out of scope.* | – | – | – | FR-45 |

### 2.3 Reliability and robustness (`QG2`)

| ID | Requirement | Context | Verification | Prio | Trace |
| :---- | :---- | :---- | :---- | :---: | :---- |
| **NFR-20** | On correctly performed recordings with injected tracking noise (landmark jitter and dropped landmarks), the system shall show at most 1 false correction per 5 min of practice. | OC-2 with noise injection | **T:** Replay at 3 noise levels; count corrections on correct performances. | E | FR-29, FR-44, QG2 |
| **NFR-21** | Landmarks below the visibility threshold shall be excluded from the comparison: 0 corrections about excluded body parts. | OC-2, unit level | **T:** Unit tests with low-confidence landmarks; replay of occlusion recordings. | E | FR-37, FR-44, QG2 |
| **NFR-22** | If tracking is lost during practice, the system shall indicate this within 500 ms. | OC-1, OC-2 | **T:** Recordings with occlusion; measure the delay of the indication. | E | FR-37, FR-44, QG2 |
| **NFR-23** | Tracking gaps of up to 200 ms shall not reset the progress (time-based, independent of the frame rate). | OC-2 | **T:** Recordings with cut-out segments of 100, 200 and 300 ms. | E | FR-29, FR-37, QG2 |
| **NFR-24** | The comparison shall resume within 1 s after the Learner is fully visible again. | OC-1, OC-2 | **T:** Re-entry recordings; measure the recovery time. | E | FR-37, QG2 |
| **NFR-25** | A 30 min practice session shall run without crash and with memory growth of at most 10 %. | OC-1 | **T:** Soak test with a looped replay. | E | FR-27 |
| **NFR-26** | If the camera is disconnected during practice, the system shall report this within 2 s. | OC-1 | **T:** Unplug the webcam during a session (10 runs); measure the delay. | E | FR-60 |
| **NFR-27** | A Dance Routine shall be stored atomically: after a cancellation (FR-13), a failed extraction (FR-14), an application crash or a forced shutdown during extraction, 0 partial Dance Routines shall exist. | OC-1 | **T:** Kill the process at 5 random points during extraction; inspect the Dance Routine list. | E | FR-07, FR-13 – FR-15 |
| **NFR-28** | After a restart, 100 % of previously saved Dance Routines shall load. | OC-1 | **T:** Compare the Dance Routine list before and after restart (10 Dance Routines). | E | FR-15, FR-19 |
| **NFR-29** | Invalid imports (corrupt file, zero-byte file, audio only, wrong extension, too long, no or several persons) shall be rejected or warned in 100 % of test cases within 5 s, with a message naming the cause. The application shall not crash. | OC-1, OC-2 | **T:** Negative tests with a prepared set of at least 10 invalid files. | E | FR-05, FR-06, FR-14, FR-57 |

### 2.4 Usability (`QG5`)

| ID | Requirement | Context | Verification | Prio | Trace |
| :---- | :---- | :---- | :---- | :---: | :---- |
| **NFR-30** | At least 80 % of at least 5 first-time Learners shall complete import, calibration and the start of the first practice within 5 min of active time (waiting for extraction excluded) without help. | OC-1, first use | **T:** Moderated usability test with task timing. | E | FR-01, FR-16 – FR-18, FR-20 – FR-23 |
| **NFR-31** | At least 80 % of test participants shall correctly name the body part to correct from the displayed feedback, across 5 test poses. | OC-1 | **T:** Usability test with questions per feedback screen. | E | FR-40, FR-41 |
| **NFR-32** | During calibration, a hint shall appear within 1 s if the full body is not visible. | OC-1 | **T:** Step out of the frame and measure the delay (10 runs). | E | FR-22, FR-23 |
| **NFR-33** | The System Usability Scale (SUS) score shall be at least 70. | OC-1, at least 5 test participants | **T:** SUS questionnaire after the usability test. | C | FR-23, FR-40, FR-41 |
| **NFR-34** | Deviation levels (matching / small / large) shall be distinguishable without colour alone (for example line style or label) and under simulated deuteranopia, protanopia and tritanopia. | OC-1 | **I:** Review with a colour-blindness simulator. | C | FR-40, FR-41 |
| **NFR-35** | Progress, hints, round summary and completion message shall be readable from 2 m on a 13–15″ laptop screen (character height at least 1.5 % of the screen height). | OC-1 | **I:** Check the font sizes in the UI; **D:** read the screen from 2 m. | C | FR-35, FR-36, FR-41, FR-64 |
| ~~NFR-36~~ | *Withdrawn after team review: keyboard and presenter remote control describes a function, so it is specified as `FR-67`.* | – | – | – | FR-67 |
| **NFR-52** | At least 80 % of at least 5 test participants shall correctly name, from the round summary, which ReferencePose of the section they did not match. | OC-1, Section Loop practice | **T:** Usability test with one prepared mistake per round. | C | FR-64, G3.2 |

### 2.5 Security and privacy (`QG4`)

| ID | Requirement | Context | Verification | Prio | Trace |
| :---- | :---- | :---- | :---- | :---: | :---- |
| **NFR-37** | Camera frames, poses and videos shall not be sent over the network: 0 outbound connections carrying such data. | OC-1, 10 min session, network monitored | **I:** Network monitor during a session. | E | FR-52, QG4 |
| **NFR-38** | The pose model shall be bundled: all functions shall work with the network disabled. | OC-1, network disabled | **T:** Run all essential FRs offline. | E | FR-24, FR-52, QG4 |
| **NFR-39** | No camera frame shall be stored persistently: after a 10 min session the file system shall contain 0 new image or video files. | OC-1 | **I:** File system diff after a session. | E | FR-53, QG4 |
| **NFR-40** | Deleting a Dance Routine shall remove 100 % of its files (ReferenceVideo, ReferencePoseSequence). | OC-1 | **I:** File system diff before and after deleting a Dance Routine. | E | FR-19, QG4 |

### 2.6 Maintainability and extensibility (`QG3`)

| ID | Requirement | Context | Verification | Prio | Trace |
| :---- | :---- | :---- | :---- | :---: | :---- |
| **NFR-41** | A new learning mode shall be addable without changes to existing practice components except one registration entry. | Development, existing code base | **I:** Review the code change that adds the second learning mode Section Loop (`FR-61` – `FR-65`): apart from new components, only one registration entry may change. | E | FR-55, FR-56, FR-61 – FR-65, QG3, T3 |
| **NFR-42** | The pose-estimation library and the camera shall be accessed only through own interfaces. The core (filtering, normalisation, comparison, learning modes) shall contain 0 imports of the library or the camera API. | Development, build | **I:** Static dependency check in the build. | E | FR-20, FR-27, FR-28, QG3, T2 |
| **NFR-43** | A replay adapter (video file) shall replace the camera with 0 changes to the core. | Development, replay of a recorded video instead of the camera | **D:** Run the practice loop with the replay adapter. | E | FR-20, FR-27, QG3, T2 |
| **NFR-44** | The reference pipeline and the practice loop shall share only the stored, versioned ReferencePoseSequence (and the pose-estimation component). Each shall run and be tested alone with a fixture file. | Development, fixture file | **I:** Dependency check; **T:** Run each pipeline alone. | E | FR-08 – FR-15, FR-28, QG3 |
| **NFR-45** | Core logic shall be testable without camera and GUI, with at least 70 % line coverage. | OC-2, automated test run (CI) | **T:** Coverage report in CI. | C | FR-29, FR-30, FR-39, FR-42 |
| **NFR-46** | The practice loop shall produce identical output (0 differences) in two replays of the same recording. | OC-2 | **T:** Compare the outputs of two replays. | C | FR-27 – FR-31, FR-39 |
| **NFR-47** | All assumed values (match threshold, visibility threshold, hold duration, minimum number of poses, maximum video duration, Section Loop time window and playback speeds, accepted formats) shall be changeable in one configuration file without rebuilding; 0 such values shall be hard-coded. | Development, configuration file | **I:** Code review; **T:** Change each value and verify the effect at the next session. | C | FR-02, FR-14, FR-22, FR-34, FR-42, FR-57, FR-62, FR-64 |

### 2.7 Portability and compatibility

| ID | Requirement | Context | Verification | Prio | Trace |
| :---- | :---- | :---- | :---- | :---: | :---- |
| **NFR-48** | The application shall run on Windows 11, macOS and Linux (assumed versions: current releases) with a similarity score difference of at most 5 percentage points between systems. | One laptop per operating system (Windows 11, macOS, Linux) | **T:** Same test recording on each system. | C | G4 |
| **NFR-49** | A team member not involved in the setup shall build and install the application from source in at most 30 min following the README. | Clean team laptop | **T:** Timed installation. | C | G4 |
| **NFR-50** | The system shall work with the built-in webcam or one external USB camera (one at a time) with a resolution between 640×480 and 1920×1080 and at least 15 fps. | OC-1 | **T:** Run calibration and practice with 2 different cameras, one after the other. | E | FR-20, FR-27 |
| **NFR-51** | The system shall import MP4 (H.264) reference videos up to 1080p, 30 fps and 3 min length. | OC-1 | **T:** Import a 3 min test video. | E | FR-02, FR-57 |
| **NFR-53** | The application shall be installable with a standard installer of the operating system, without command-line steps; at least 80 % of at least 5 test participants shall complete installation and first start within 10 min. | OC-1, first use | **T:** Timed installation by test participants on their own laptops. | C | G1, G4 |

---

## 3. Traceability Overview (backward)

The complete traceability matrix is in [`../traceability/traceability-matrix.md`](../traceability/traceability-matrix.md).

### 3.1 Quality goal → NFR

| Quality goal | NFR |
| :---- | :---- |
| QG1 Fast Feedback | NFR-01 – NFR-14 |
| QG2 Robustness Against Tracking Noise | NFR-15 – NFR-29 |
| QG3 Easy Extensibility | NFR-41 – NFR-47 |
| QG4 Privacy & Local Data Control | NFR-37 – NFR-40 |
| QG5 Easy to Use While Dancing | NFR-30 – NFR-35, NFR-52, NFR-53 |
| (no quality goal; portability) | NFR-48 – NFR-51 |

### 3.2 FR section → NFR

| FR section | NFR |
| :---- | :---- |
| 2.1 Import (FR-01 – FR-07, FR-57) | NFR-27 – NFR-30, NFR-51 |
| 2.2 Extract (FR-08 – FR-15) | NFR-07 – NFR-09, NFR-15, NFR-27, NFR-44 |
| 2.3 Select and delete (FR-16 – FR-19) | NFR-14, NFR-28, NFR-30, NFR-40 |
| 2.4 Calibrate (FR-20 – FR-26, FR-58, FR-66) | NFR-11, NFR-12, NFR-30, NFR-32, NFR-42, NFR-43, NFR-50 |
| 2.5 Practice (FR-27 – FR-38, FR-59, FR-60) | NFR-01 – NFR-06, NFR-13, NFR-17, NFR-20 – NFR-26, NFR-34, NFR-35 |
| 2.6 Feedback (FR-39 – FR-44) | NFR-01, NFR-02, NFR-16, NFR-18, NFR-20, NFR-21, NFR-31, NFR-33, NFR-34, NFR-35 |
| 2.7 Timing (FR-45, withdrawn) | NFR-19 (withdrawn) |
| 2.8 Control (FR-46 – FR-51, FR-67) | NFR-10 |
| 2.9 Local (FR-52, FR-53) | NFR-37 – NFR-40 |
| 2.10 Learning modes and Section Loop (FR-55, FR-56, FR-61 – FR-65) | NFR-35, NFR-41 – NFR-43, NFR-47, NFR-52 |

---

## 4. Conflicts and Resolved Gaps

### 4.1 Conflicts between NFRs

| ID | Conflict | Resolution |
| :---- | :---- | :---- |
| **NC-01** | **Latency vs. robustness:** smoothing of landmarks (FR-29) reduces jitter (NFR-20) but adds delay (NFR-01, NFR-03). | Choose the smoothing strength so that the overlay is still rated as without noticeable delay (NFR-01) and test both together in the prototype. |
| **NC-02** | **Accuracy vs. speed:** a more precise pose model improves NFR-16 – NFR-18 but costs CPU time (NFR-04 – NFR-06, NFR-13). | Choose the model variant in the prototype by measuring accuracy and frame rate on the reference laptop. |
| **NC-03** | **Hold duration vs. responsiveness:** the hold duration of 0.5 s (FR-34) delays progression by design; it must not be counted as delay. | NFR-03 only rates the transition after the hold. |
| **NC-04** | **Readability vs. layout:** large text for 2 m (NFR-35) competes with camera view, target skeleton and video frame side by side (FR-32). | Test the layout at 2 m with a mock-up before the prototype. |

### 4.2 Gaps found in the functional requirements

| ID | Gap | Resolution |
| :---- | :---- | :---- |
| **NG-01** | No FR for a camera disconnect **during** practice. | Resolved by FR-60; NFR-26 now only sets the detection time. |
| **NG-02** | FR-40 used colours only. | Resolved: FR-40 requires a second cue that does not rely on colour. |
| **NG-03** | No maximum video length for imports. | Resolved by FR-57 (3 min, decision E7) and NFR-51. |
| **NG-04** | The ReferencePose criterion was missing, so NFR-15 was not verifiable. | Resolved by business rule `BR-01` (decision E8). |
| **NG-05** | FR-43 did not reference measurable real-time criteria. | Resolved: FR-43 references NFR-01 – NFR-06 (decision E4). |

### 4.3 Revision

Revise this list when the functional scope, workload assumptions, stakeholder priorities or feasibility constraints change, and after the calibration in the pose-estimation prototype (all `[A]` values).

---

## 5. ID Mapping (previous version → this version)

The first version had 29 NFRs. Requirements with several criteria were split; in version 4 the development context `OC-3` was replaced by a specific context for each affected NFR, and `NFR-14` was reduced from 50 to 20 Dance Routines; the previous `NFR-03` and `NFR-13` were also corrected (fps target and minimum with rationale; time-based gap tolerance). `NFR-52` (Section Loop summary) and `NFR-53` (installation) were added after the validation survey. After the team review, `NFR-36` (keyboard and presenter remote) was moved to the functional requirements as `FR-67`.

| Previous | Now | Previous | Now | Previous | Now |
| :---- | :---- | :---- | :---- | :---- | :---- |
| NFR-01 | NFR-01 | NFR-11 | NFR-19 | NFR-21 | NFR-37, NFR-38 |
| NFR-02 | NFR-02, NFR-03 | NFR-12 | NFR-20, NFR-21 | NFR-22 | NFR-39, NFR-40 |
| NFR-03 | NFR-04, NFR-05, NFR-06 | NFR-13 | NFR-22 – NFR-24 | NFR-23 | NFR-41 |
| NFR-04 | NFR-07 – NFR-09 | NFR-14 | NFR-25, NFR-26 | NFR-24 | NFR-42, NFR-43 |
| NFR-05 | NFR-10 – NFR-12 | NFR-15 | NFR-27, NFR-28 | NFR-25 | NFR-44 |
| NFR-06 | NFR-13, NFR-14 | NFR-16 | NFR-29 | NFR-26 | NFR-45, NFR-46 |
| NFR-07 | NFR-15 | NFR-17 | NFR-30 | NFR-27 | NFR-47 |
| NFR-08 | NFR-16 | NFR-18 | NFR-31 – NFR-33 | NFR-28 | NFR-48, NFR-49 |
| NFR-09 | NFR-17 | NFR-19 | NFR-34, NFR-35 | NFR-29 | NFR-50, NFR-51 |
| NFR-10 | NFR-18 | NFR-20 | NFR-36 (now FR-67) | | |
