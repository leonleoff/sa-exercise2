# Requirements Sources

Sources of requirements beyond the stakeholders (see [`../stakeholders/stakeholder-table.md`](../stakeholders/stakeholder-table.md)). The categories follow the lecture (SA02 Requirements Elicitation, slide 15).

**Assumptions** (status in [`../validation/verification-validation-report.md`](../validation/verification-validation-report.md), section 5):

- **A1:** Dance Teacher runs locally. Camera images and videos do not leave the Learner's computer.
- **A2:** Learners import their own reference videos and are responsible for having the rights to use them.

| ID | Category | Source | Description | Relevance |
| :--- | :--- | :--- | :--- | :--- |
| **RS-01** | Existing documentation | Project idea (PIBA) | Our own description of the problem, the idea and the expected benefits. | **High.** Basis for the goal model and the system scope. |
| **RS-02** | Existing documentation | Reference videos (teaching material) | Dance videos that Learners will import, e.g. online tutorials or recordings from a class. | **Medium.** Determine requirements on file formats, video quality, camera angle and number of dancers per video. |
| **RS-03** | Existing documentation | Documentation of pose estimation libraries, e.g. MediaPipe [1] and OpenPose [2] | MediaPipe detects 33 body landmarks in images, videos or a live camera feed; the model is downloaded and run locally [1]. OpenPose may only be used for non-commercial research [3]. | **Medium.** Shows what is feasible on a local computer and which license constraints exist. Not a technology decision. |
| **RS-04** | Products of competitors | Just Dance, Camera Controller (Ubisoft) | A phone camera tracks the player; the closer the moves match the on-screen coach, the higher the score [4]. | **High.** Closest commercial product, but a game: fixed song list, one score per move, no information *which* body part is wrong. Dance Teacher differs by own ReferenceVideos, per-body-part corrections, Pose-by-Pose and Section Loop practice, and local processing on a laptop. Source for the real-time overlay idea (`G2.3`). |
| **RS-05** | Products of competitors | Video-based dance learning apps: STEEZY Studio [5], Dancer Cam [6], Dance.io [7] | Play a dance video with mirror mode, section looping and speed control, and show the learner's camera image next to it as a mirror [5][6]. | **High.** Defines the features users already expect: mirror mode (`FR-58`, decision E5), section looping and speed control (`FR-61`, `FR-62`, decision E13). Dance Teacher adds automatic comparison with the reference. |
| **RS-06** | Laws | EU General Data Protection Regulation (GDPR) | Camera images of persons are personal data. The GDPR does not apply to purely personal or household activities, Art. 2(2)(c) [8], as long as the data is not used commercially or made public [9]. | **Medium.** With A1, private use is likely exempt. Still guides privacy requirements, e.g. no data transfer and deletable recordings. Fully relevant if dance schools use the system. |
| **RS-07** | Laws | German Copyright Act (UrhG), § 2 | Works of dance (choreographies), music and films are protected works [10]. | **Medium.** Reference videos are usually protected. With A2, the system keeps videos local and offers no sharing, upload or import from video platforms (decision E2). |
| **RS-08** | Laws | EU AI Act, Annex III | AI systems that evaluate learning outcomes in educational institutions are classified as high-risk [11]. | **Low.** A private practice tool is likely not covered. Must be reassessed if dance schools use it to grade students. |
| **RS-09** | Norms, standards | ISO 9241-110:2020, interaction principles | General principles for designing the interaction between users and interactive systems [12]. | **Low.** Checklist for usability requirements, e.g. feedback that is readable while dancing at a distance from the screen (`NFR-35`) and control without the mouse (`FR-67`). |
| **RS-10** | Research literature | Sigrist et al. (2013): augmented feedback in motor learning [13] | Review of visual, auditory and haptic feedback for learning movements, including when feedback during the movement helps and when it does not. | **High.** Basis for requirements on when and how feedback is given: live overlay in Pose-by-Pose (`UC6`) and feedback after each round in Section Loop (`FR-64`). |
| **RS-11** | Research literature | Chan et al. (2011): VR dance training system using motion capture [14] | Dance training system based on imitating a teacher and receiving feedback; test subjects found it motivating. | **High.** Closest research system. It uses motion capture, so its accuracy cannot be assumed for a camera-only setup. |
| **RS-12** | Quality models | ISO/IEC 25010 quality model, as presented in the lecture [15] | Product quality characteristics (e.g. performance efficiency, usability, security) and quality in use (e.g. freedom of risk). | **High.** Checklist for the non-functional requirements (Task 8), e.g. feedback delay, confidentiality of camera data, health risk mitigation. |
| **RS-13** | Stakeholder survey | Online survey "How do you practise dancing?" with 10 dancers (learners and teachers), December 2026; anonymised results in the V&V report | How dancers practise today, which learning mode they prefer, which devices they use, how important privacy and easy setup are. | **High.** Validates goals and scenarios; led to Section Loop (E13), the solo decision (E14), `QG5` and `NFR-53`. Small, self-selected sample. |

`RS-13` is a stakeholder source (it reaches `SH-03` and `SH-04` directly); it is listed here so that all inputs of the requirements are in one table.

**Not applicable:** Legacy systems (Dance Teacher is a new product and replaces no existing system) and corporate strategies (student project without a company behind it).

## References

All links checked on 2026-11-27.

1. Google AI Edge: *Pose landmark detection guide*. https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker
2. OpenPose repository. https://github.com/CMU-Perceptual-Computing-Lab/openpose
3. OpenPose license. https://github.com/CMU-Perceptual-Computing-Lab/openpose/blob/master/LICENSE
4. Ubisoft: *Revolutionising Motion Gaming: The Camera Controller Feature*. https://www.ubisoft.com/en-us/game/just-dance/2026/news-updates/2UBGhF4xWMLAVVFMmTCWwn/revolutionising-motion-gaming-the-camera-controller-feature
5. STEEZY Help Center: *Taking a Class*. https://steezy.zendesk.com/hc/en-us/articles/360052412431-Taking-a-Class
6. Dancer Cam, App Store listing. https://apps.apple.com/ca/app/dancer-cam/id1613722114
7. Dance.io, App Store listing. https://apps.apple.com/at/app/dance-io-mirror-loop-slow/id6748628387?l=en-GB
8. Regulation (EU) 2016/679 (GDPR), EUR-Lex. https://eur-lex.europa.eu/eli/reg/2016/679/oj
9. Data Protection Commission (Ireland): *What is the household exemption?* https://dataprotection.ie/en/faqs/general/what-household-exemption
10. § 2 UrhG, Gesetze im Internet. https://www.gesetze-im-internet.de/urhg/__2.html
11. European Commission, AI Act Service Desk: *Annex III*. https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3
12. ISO 9241-110:2020. https://www.iso.org/standard/75258.html
13. Sigrist, R., Rauter, G., Riener, R., Wolf, P. (2013). Augmented visual, auditory, haptic, and multimodal feedback in motor learning: A review. *Psychonomic Bulletin & Review*, 20(1), 21-53. https://doi.org/10.3758/s13423-012-0333-8
14. Chan, J. C. P., Leung, H., Tang, J. K. T., Komura, T. (2011). A Virtual Reality Dance Training System Using Motion Capture Technology. *IEEE Transactions on Learning Technologies*, 4(2), 187-195. https://doi.org/10.1109/TLT.2010.27
15. Lecture slides SA02 Requirements Elicitation, slides 16-17 (ISO/IEC 25000 family, ISO/IEC 25010 quality model).

## Notes

- RS-06 to RS-08 reflect our own reading of the law, not legal advice. They are listed as assumption `A3` in the V&V report.
- Candidate sources were collected with AI assistance (brainstorming). The team selected the sources and checked all links and the statements taken from them on 2026-11-27 (see the AI usage statement).
