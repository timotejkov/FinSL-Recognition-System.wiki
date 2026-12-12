# FinSL Recognition System — Product Requirements Document

Version 0.1 (draft) · 2026-12-12 · Product owner: Timotej

## 0. Document control

This PRD defines version 1.0 of an open-source Finnish Sign Language (FinSL, *suomalainen viittomakieli*) recognition system and the path beyond it. Requirements use "shall" (mandatory), "should" (recommended) and "may" (optional), carry stable IDs, and are prioritised with MoSCoW, following the structure of ISO/IEC/IEEE 29148:2018 for stakeholder and system requirements.

| Field | Value |
| --- | --- |
| Document | FinSL Recognition System, Product Requirements Document |
| Version | 0.1 (first full draft) |
| Status | Draft for review |
| Product owner | Timotej |
| Licence of this document | CC BY 4.0 (proposed) |
| Review cycle | At each milestone gate (section 12) |

### Change log

| Version | Date | Change |
| --- | --- | --- |
| 0.1 | 2026-12-12 | First complete draft |

### Glossary

| Term | Meaning |
| --- | --- |
| FinSL | Finnish Sign Language, the national sign language of Finland (ISO 639-3: fse) |
| FinSSL | Finland-Swedish Sign Language, a separate, endangered sign language of Finland |
| Gloss / ID-gloss | A unique written label for a sign lexeme, used for annotation; here aligned with Suomen Signbank IDs |
| Fingerspelling | Spelling written words letter by letter with the manual alphabet |
| ISLR | Isolated sign language recognition: one sign per clip, classified into a vocabulary |
| CSLR | Continuous sign language recognition: a gloss sequence from continuous signing |
| SLT | Sign language translation: signing to spoken-language text (Finnish) |
| Sign spotting | Detecting and locating known signs inside continuous signing |
| Landmarks / pose | 2D or 3D keypoints of body, hands and face extracted from video |
| Signer-independent | Evaluated only on people who never appear in training data |
| Top-k accuracy | Share of samples whose true label is among the k highest-ranked predictions |
| CER / WER | Character / word error rate (edit distance divided by reference length) |
| ECE | Expected calibration error: gap between predicted confidence and observed accuracy |

## 1. Overview and problem statement

No openly licensed, production-grade recognition system exists for Finnish Sign Language. FinSL has constitutional protection in Finland since 1995 and is the subject of the [Sign Language Act 359/2015](https://www.finlex.fi/en/legislation/translations/2015/eng/359), yet its users still cannot rely on everyday software that understands signing the way speech recognition understands Finnish.

**Who is affected.** The Finnish Association of the Deaf estimates about 3,000 deaf, hard-of-hearing and deafblind FinSL users, rising to about 5,500 when hearing children and siblings of deaf people are counted; Kela counted 2,814 people entitled to FinSL interpreting in 2018 ([UNESCO survey, Kuurojen Liitto](https://kuurojenliitto.fi/wp-content/uploads/2019/05/Unesco_Survey_of_World_Languages_FinSL_211218..pdf)). The same source reports that users under 15 have fallen to 3–6% of the community and that most of the FinSL lexicon is still undescribed. A small, ageing community and thin digital resources make FinSL a low-resource language for machine learning.

**What exists for ASL and why it does not transfer directly.**

- The reference project, [ASL-Recognition-System](https://github.com/Muhib-Mehdi/ASL-Recognition-System) (MIT licence), uses MediaPipe's 21 hand landmarks per frame, a 42-feature normalised (x, y) vector, and a 3-layer dense network (128-64-32, Mish, dropout 0.3) exported to TensorFlow Lite (about 4.8 MB, under 10 ms on CPU). It classifies 26 static ASL letters with a reported 96.8% test accuracy on about 22,000 samples. Its own roadmap lists dynamic signs, word-level recognition, transformers and transfer learning as future work.
- That design is a sound starting point for *static* handshapes but cannot recognise signs defined by movement, two hands, location on the body or non-manual markers (mouthing, eyebrows, head), which carry grammatical meaning in FinSL.
- Large ASL efforts show what does work at scale: pose-based sequence models trained on tens of thousands of signer-diverse clips. Examples are Google's Kaggle competitions on isolated signs and fingerspelling, [PopSign ASL v1.0](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html) (175,023 usable clips, 250 signs, 47 Deaf signers), [ASL Citizen](https://arxiv.org/abs/2304.05934v2) (83,399 videos, 2,731 signs, 52 signers) and [WLASL](https://arxiv.org/abs/1910.11006v2) (2,000+ words, 100+ signers).
- Low-resource results are the most relevant evidence. For Icelandic Sign Language, a pose transformer (SPOTER) pretrained on ASL Citizen and fine-tuned on 1,845 Icelandic clips raised top-1 accuracy on a 117-sign task from 23.9% to 47.9% ([Ingimundarson et al., 2026](https://arxiv.org/pdf/2609.25862)). [OpenHands](https://arxiv.org/pdf/2110.05877) showed that self-supervised pose pretraining more than doubled accuracy at 3 samples per class (15.2% to 35.4%).
- Earlier FinSL-specific recognition work is limited to small prototypes, such as a VGG16 classifier for static alphabet handshapes in a 2024 JAMK thesis ([Van Eynde](https://theseus.fi:443/handle/10024/877716)), which reported no numeric accuracy.

**Problem statement.** Developers of apps, public services and commercial products have no reusable, openly licensed, measurably reliable component that turns FinSL signing captured by an ordinary camera into structured, machine-readable output. Building one requires (1) FinSL data under licences that permit commercial reuse, (2) models that transfer knowledge from high-resource sign languages, (3) an evaluation protocol that measures signer-independent, real-world performance and fairness, and (4) privacy-preserving, embeddable SDKs.

## 2. Goals and non-goals

Version 1.0 delivers signer-independent recognition of FinSL fingerspelling and a curated vocabulary of isolated signs, on-device, through open SDKs; continuous recognition and translation follow as later phases.

### Product goals

| ID | Goal | Measured by |
| --- | --- | --- |
| G1 | Recognise the full FinSL manual alphabet, including Å, Ä, Ö and movement letters, and fingerspelled words | Character error rate (section 11) |
| G2 | Recognise at least 500 isolated FinSL signs chosen for public-service, health and everyday domains | Signer-independent top-1 and top-5 accuracy |
| G3 | Run in real time on mid-range phones and laptops without sending video to a server | p95 latency, frame rate, model size |
| G4 | Be embeddable by third parties through stable, documented Web, Android, iOS and Python SDKs and a self-hostable service | SDK coverage, API stability, integration time |
| G5 | Be reliable and fair across signers, cameras, lighting and demographic groups | Subgroup accuracy gap, calibration, abstention quality |
| G6 | Be fully open: code, model weights, evaluation sets and documentation, with licences that permit commercial use | Licence audit passes for every released artefact |
| G7 | Be reproducible: every published number can be regenerated from tagged code, data manifests and seeds | Reproduction by an independent party |
| G8 | Be co-designed with and governed together with the Deaf community | Community advisory participation at each gate |

### Non-goals for version 1.0

- **Full FinSL-to-Finnish translation.** SLT of free conversation is an open research problem even for high-resource languages; v1.0 outputs signs and spelled words, not fluent Finnish sentences.
- **Replacing human interpreters.** The system shall not be marketed or deployed as a substitute for qualified FinSL interpreters in legal, medical, emergency or other high-stakes settings.
- **Sign generation or avatars.** Producing FinSL from text is a separate product.
- **Finland-Swedish Sign Language.** FinSSL has very few signers and is excluded from v1.0; the data model shall still allow it as a separate language code later.
- **Identifying or profiling people.** The system shall not identify signers, infer emotion, or infer protected characteristics.
- **Specialised hardware.** No depth cameras, gloves or sensors; an ordinary RGB camera is the only required input.
- **Owning end-user apps.** The project ships reference demos, not commercial consumer apps; those are built by integrators.

## 3. Users, stakeholders and personas

The system has two direct user groups, Deaf signers who interact with products built on it and developers who integrate it, plus organisations that govern, fund or deploy it.

### Stakeholders

| Stakeholder | Interest | Role in the project |
| --- | --- | --- |
| Deaf and hard-of-hearing FinSL users | Accurate, respectful tools; control over their data and image | Primary end users, co-designers, data contributors, advisory board |
| Finnish Association of the Deaf (Kuurojen Liitto) | Language rights, quality of lexical resources | Community partner, lexicon and Suvi dictionary steward |
| University of Jyväskylä Sign Language Centre | Corpus linguistics, CFinSL and Suomen Signbank | Data and annotation partner, gloss standard owner |
| FinSL interpreters and interpreter trainers (e.g. Humak) | Tools that support, not displace, interpreting | Domain experts, evaluators |
| Learners of FinSL (families of deaf children, students) | Practice and feedback | End users of learning apps |
| App and product developers | Reliable SDK, clear licence, small models | Integrators |
| Public-service organisations (Kela, municipalities, wellbeing services counties) | Accessibility obligations, GDPR compliance | Deployers |
| Researchers | Benchmarks, reproducibility, extensibility | Contributors, users of evaluation suites |
| Maintainers and funders | Sustainability, impact | Governance |

### Personas

**Aino, 34, Deaf, native FinSL signer.** Uses a smartphone daily. Wants to look up an unfamiliar sign she saw by signing it to her phone, and to fill short service forms by fingerspelling names and addresses instead of typing. Rejects tools that record her face to a cloud without clear consent.

**Mikko, 41, hearing parent of a deaf child.** Learning FinSL in evening classes. Wants an app that tells him whether his handshape and movement for a sign are recognisable, and suggests the right sign when he gets it wrong.

**Sanna, 29, mobile developer at a Finnish health-tech company.** Needs an SDK that runs on-device, returns calibrated confidence, works in Finnish and Swedish UIs, has an Apache-style licence, and can be added in a day.

**Jari, 52, accessibility lead at a municipality.** Must meet Web Accessibility Directive and GDPR obligations. Wants a kiosk or web form that lets FinSL users start a service request by signing a topic, with a fallback to a remote interpreter.

**Dr. Laine, researcher in sign language technology.** Needs open signer-independent benchmarks, baseline models and reproducible training to publish comparable results on FinSL.

## 4. Use cases and user stories

Six use cases drive v1.0; each maps to the requirements in section 6.

| ID | Use case | Primary actor | Recognition tier | Release |
| --- | --- | --- | --- | --- |
| UC1 | Sign-to-dictionary lookup: sign once, get ranked matching entries (Suvi / Signbank) | Aino, Mikko | Isolated | v1.0 |
| UC2 | Fingerspelled text entry for names, addresses and codes into forms | Aino, Jari | Fingerspelling | v1.0 |
| UC3 | Learning feedback: did the system recognise the sign the learner intended, with confidence and nearest alternatives | Mikko | Isolated | v1.0 |
| UC4 | Signed command or topic selection in kiosks and service flows (for example choosing "appointment", "prescription", "interpreter") | Aino, Jari | Isolated, small closed vocabulary | v1.0 |
| UC5 | Developer integration and on-premise deployment | Sanna, Jari | All | v1.0 |
| UC6 | Benchmarking and research extension | Dr. Laine | All | v1.0 |
| UC7 | Sign spotting in continuous signing for search and annotation support | Researchers, annotators | Spotting | v2.0 |
| UC8 | Continuous recognition to gloss sequences, as input to future translation | Researchers | Continuous | v3.0 (research) |

### User stories

- As a **Deaf user**, I want to sign a word to my phone and see the top five matching dictionary entries with their videos, so that I can find a sign or its Finnish equivalent without typing.
- As a **Deaf user**, I want to fingerspell my surname and see it appear letter by letter with the option to correct it, so that I can fill forms in my own language.
- As a **learner**, I want to know when my sign was not recognised confidently, and which sign it was closest to, so that I can practise correctly.
- As a **service designer**, I want to restrict recognition to the 20 signs relevant to my flow and get an "unknown" result for anything else, so that wrong guesses do not trigger wrong actions.
- As a **developer**, I want an on-device SDK with one function to start recognition and a typed result stream, so that I can integrate in less than a day.
- As a **privacy officer**, I want assurance that video never leaves the device unless the user opts in, so that the deployment needs minimal personal-data processing.
- As a **researcher**, I want a frozen, signer-independent test set with a public leaderboard, so that my results are comparable with others.

## 5. Scope and recognition tiers

The recommended scope is to ship fingerspelling and isolated-sign recognition first, add sign spotting second, and treat continuous recognition as a research track. This ordering matches data availability, the maturity of published methods, and the use cases with the clearest value.

| Tier | What it recognises | Evidence it is feasible | Main data need | Release |
| --- | --- | --- | --- | --- |
| T1 Fingerspelling | FinSL manual alphabet letters (static and with movement) and spelled sequences, decoded to text | ASL fingerspelling solved at scale with CTC/sequence models in Google's Kaggle challenge ([NVIDIA](https://blogs.nvidia.com/blog/2023/10/23/nvidia-life-kaggle-ai-contest-sign-language-recognition)); reference repo shows static letters with a tiny model | About 30 letters × 100+ signers, plus spelled words and names | v1.0 |
| T2 Isolated signs | One citation-form sign per segment, classified into a closed vocabulary with an "unknown" option | Pose transformers and 1D-CNN hybrids reach 80%+ top-1 on 250-sign ASL sets ([PopSign](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html), [2nd place GISLR](https://github.com/ffs333/2nd_place_GISLR)); transfer works for low-resource SLs ([Icelandic](https://arxiv.org/pdf/2609.25862)) | 20–50 clips per sign from 30+ signers for 500 signs | v1.0 (500), v2.0 (2,000) |
| T3 Sign spotting | Known signs located in continuous signing with timestamps | Builds on T2 plus segmentation; CFinSL gloss annotations give natural training data | Gloss-aligned continuous video | v2.0 |
| T4 Continuous recognition | Gloss sequences from natural signing | Unified pretraining such as [Uni-Sign](https://arxiv.org/pdf/2501.15187v2) reaches about 26–27% WER on Chinese SL with about 2,000 hours of video; FinSL has about 15 hours annotated | Hundreds of hours of annotated FinSL | v3.0 research |
| T5 Translation to Finnish | Fluent Finnish text | Not production-ready for any SL with conversational quality | Large parallel corpora | Out of scope |

**Linguistic scope.** The model shall cover the manual channel (handshape, orientation, location, movement, two-handedness) and should use non-manual features (mouth, eyebrows, head) available from face landmarks, because many FinSL minimal pairs differ in mouthing or location rather than handshape. Regional and generational variants of a sign shall be stored as variants of one lexeme where Signbank does so.

**Reuse from the reference ASL project.** The capture loop, landmark normalisation, data-collection modes and TFLite export pattern are reused for T1 static letters. Its per-frame dense classifier is replaced by sequence models for movement letters and signs, and its alphabet is redefined for FinSL.

## 6. Functional requirements

Thirty-six requirements in eight groups define v1.0 behaviour; "M" is Must, "S" Should, "C" Could, "W" Won't for v1.0.

### 6.1 Capture and landmark extraction

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-CAP-01 | The system shall accept live camera frames and pre-recorded video (MP4, WebM) as input. | M | All |
| FR-CAP-02 | The system shall extract per-frame body, hand and face landmarks on-device using a pluggable pose backend; the default backend shall be MediaPipe Holistic Landmarker (33 pose, 478 face, 21 per hand), available for Web, Android, iOS and Python ([docs](https://developers.google.com/edge/mediapipe/solutions/vision/holistic_landmarker)). | M | All |
| FR-CAP-03 | The system shall report per-frame tracking quality (hands detected, landmark confidence, signer in frame) and expose it to the host app. | M | UC1–UC4 |
| FR-CAP-04 | The system shall give real-time guidance when capture conditions are poor (signer too far, hands out of frame, too dark). | S | UC1–UC4 |
| FR-CAP-05 | The system shall handle left- and right-dominant signers by detecting the dominant hand and normalising, without requiring user configuration. | M | All |
| FR-CAP-06 | The landmark backend shall be swappable (for example RTMPose, a future MediaPipe release) behind a versioned landmark schema. | S | UC5, UC6 |

### 6.2 Preprocessing

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-PRE-01 | Landmarks shall be normalised for translation, scale and signer body proportions (shoulder-width reference) as in the reference project, extended to sequences. | M | All |
| FR-PRE-02 | Missing landmarks shall be interpolated or masked explicitly; the model shall never silently consume zeros as real positions. | M | All |
| FR-PRE-03 | A configurable landmark subset (hands, lips, eyes, eyebrows, upper body) shall be selected for the model to bound compute. | M | All |

### 6.3 Fingerspelling recognition (T1)

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-FS-01 | The system shall recognise every letter of the FinSL manual alphabet, including Å, Ä, Ö and letters that include movement, and digits 0–9. | M | UC2 |
| FR-FS-02 | The system shall decode continuous fingerspelled sequences to text without requiring pauses between letters. | M | UC2 |
| FR-FS-03 | The system shall stream partial hypotheses while spelling continues and finalise on a pause or explicit end. | M | UC2 |
| FR-FS-04 | The decoder should use an optional lexicon or Finnish character language model (names, street names, municipalities) supplied by the host app. | S | UC2 |
| FR-FS-05 | The user shall be able to correct a letter; the SDK shall expose an edit API so the host app can offer correction. | S | UC2 |

### 6.4 Isolated sign recognition (T2)

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-ISR-01 | The system shall classify a segmented sign into the v1.0 vocabulary of at least 500 FinSL lexemes, each identified by a stable Suomen Signbank ID where one exists. | M | UC1, UC3, UC4 |
| FR-ISR-02 | The system shall return a ranked list of at least the top 5 candidates with calibrated probabilities. | M | UC1, UC3 |
| FR-ISR-03 | The system shall return "unknown" (abstain) when confidence is below a configurable threshold or the sign is out of vocabulary. | M | UC3, UC4 |
| FR-ISR-04 | The host app shall be able to restrict the active vocabulary to a subset at runtime without retraining. | M | UC4 |
| FR-ISR-05 | The system shall segment sign boundaries automatically in live use (hands-up / hands-down and motion energy), with a manual push-to-sign mode as fallback. | M | UC1, UC3, UC4 |
| FR-ISR-06 | Each result shall include Finnish (and where available Swedish) translation equivalents and a link to the dictionary entry. | S | UC1 |
| FR-ISR-07 | The system should support adding new signs from few examples (few-shot enrolment via embedding similarity) for app-specific vocabulary. | C | UC4 |

### 6.5 Sign spotting and continuous recognition (T3, T4)

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-CON-01 | The system shall locate known signs in continuous video and return gloss, start and end time and confidence. | W (v2.0) | UC7 |
| FR-CON-02 | The system shall output gloss sequences from continuous signing. | W (v3.0) | UC8 |

### 6.6 Output and integration

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-OUT-01 | All recognisers shall emit results in one versioned JSON schema (section 10) with model version, timestamps and confidence. | M | UC5 |
| FR-OUT-02 | The system shall run fully on-device in Web (WASM/WebGPU), Android, iOS and desktop Python. | M | UC5 |
| FR-OUT-03 | The system shall also run as a self-hostable inference service accepting landmark streams (preferred) or video. | S | UC5 |
| FR-OUT-04 | The SDK UI components (camera view, overlay, result list) shall be available in Finnish, Swedish and English, and themable. | S | UC5 |

### 6.7 Data, training and evaluation tooling

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-DAT-01 | A consent-first data-collection app shall record prompted signs and fingerspelling, store consent records, and let contributors withdraw. | M | UC6 |
| FR-DAT-02 | Importers shall convert ELAN (.eaf) annotations from CFinSL-style corpora to the training format. | M | UC6 |
| FR-DAT-03 | Every dataset release shall have a manifest with licence, consent scope, signer IDs (pseudonymous) and split assignment. | M | UC6 |
| FR-TRN-01 | Training shall be reproducible from a tagged commit, a data manifest and a config file, on a single 24 GB GPU for the v1.0 models. | M | UC6 |
| FR-TRN-02 | Training shall support pretraining on other sign languages and fine-tuning on FinSL. | M | UC6 |
| FR-EVA-01 | An evaluation harness shall compute all section-11 metrics, including per-subgroup results, from one command. | M | UC6 |
| FR-EVA-02 | Each released model shall ship with a model card stating data, metrics, subgroup results, intended use and limitations. | M | UC5, UC6 |

### 6.8 Feedback and improvement

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-FB-01 | Host apps may let users submit a correction; the SDK shall package it as landmarks only, with explicit per-submission consent. | C | UC1–UC3 |
| FR-FB-02 | No data shall be collected by default; feedback is opt-in and off by default. | M | All |

## 7. Non-functional requirements

v1.0 must be accurate for unseen signers, respond within 300 ms on a mid-range phone, keep video on the device by default, and meet WCAG 2.2 AA in all shipped UI.

### 7.1 Accuracy and quality

All targets are signer-independent: test signers never appear in training or validation data, as in the [ASL Citizen](https://arxiv.org/abs/2304.05934v2) protocol.

| ID | Requirement | v1.0 target | Priority |
| --- | --- | --- | --- |
| NFR-ACC-01 | Fingerspelling character error rate on the frozen test set | ≤ 10% CER (stretch ≤ 6%) | M |
| NFR-ACC-02 | Isolated-sign top-1 accuracy, 500-sign vocabulary | ≥ 75% (stretch ≥ 85%) | M |
| NFR-ACC-03 | Isolated-sign top-5 accuracy, 500-sign vocabulary (dictionary lookup) | ≥ 92% | M |
| NFR-ACC-04 | Closed-vocabulary accuracy, 20-sign service subset with abstention | ≥ 97% precision at ≥ 90% coverage | M |
| NFR-ACC-05 | Calibration of reported confidence | ECE ≤ 5% | M |
| NFR-ACC-06 | Out-of-vocabulary rejection | AUROC ≥ 0.90 | S |
| NFR-ACC-07 | In-the-wild degradation (phone cameras, home lighting) versus studio test set | ≤ 8 percentage points top-1 drop | S |

### 7.2 Performance and footprint

| ID | Requirement | Target | Priority |
| --- | --- | --- | --- |
| NFR-PERF-01 | End-of-sign to result latency, p95, reference mid-range Android phone (to be named at M0) | ≤ 300 ms | M |
| NFR-PERF-02 | Fingerspelling letter display latency, p95 | ≤ 200 ms after letter is formed | M |
| NFR-PERF-03 | Landmark extraction plus recognition frame rate | ≥ 20 fps on reference phone, ≥ 30 fps on a 2022 laptop CPU | M |
| NFR-PERF-04 | Recognition model size (excluding landmark backend), quantised | ≤ 20 MB per recogniser | M |
| NFR-PERF-05 | Peak additional memory | ≤ 300 MB on mobile | S |
| NFR-PERF-06 | Battery: continuous use for 10 minutes on reference phone | ≤ 5% battery | S |
| NFR-PERF-07 | Self-hosted service throughput (landmark input) | ≥ 50 concurrent streams per 8-core CPU node | C |

### 7.3 Privacy, data protection and legal

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-PRIV-01 | Video and images shall be processed on-device by default and never transmitted or stored by the SDK unless the host app explicitly enables it. | M |
| NFR-PRIV-02 | Where data leaves the device, only landmarks shall be sent by default; face landmarks shall be reducible to a non-identifying subset (lips, brows) by configuration. | M |
| NFR-PRIV-03 | Data collection shall rely on explicit, granular, withdrawable consent under GDPR (Regulation (EU) 2016/679) art. 6(1)(a), with art. 9 safeguards applied as if video of signers were special-category data, because recordings can reveal health-related information (deafness). | M |
| NFR-PRIV-04 | A Data Protection Impact Assessment (GDPR art. 35) shall be completed before the first data collection and before any server-side deployment template is published. | M |
| NFR-PRIV-05 | Training datasets shall be pseudonymised (signer IDs, no names); released landmark datasets shall be checked for re-identification risk. | M |
| NFR-PRIV-06 | The project shall publish an EU AI Act assessment. General-purpose recognition is not in the Annex III high-risk list ([Annex III](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3)); deployers using it for public-assistance decisions, education assessment or employment must do their own classification. The system shall never perform emotion recognition or biometric categorisation. | M |
| NFR-PRIV-07 | Every shipped artefact shall respect upstream licences; a machine-readable licence inventory (SPDX) shall be generated in CI. | M |

### 7.4 Accessibility and language

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-A11Y-01 | All reference UIs shall conform to WCAG 2.2 level AA and EN 301 549, as required for Finnish public-sector services under the Act on the Provision of Digital Services (306/2019). | M |
| NFR-A11Y-02 | Instructions and errors in reference UIs shall be available as FinSL video as well as Finnish, Swedish and English text. | S |
| NFR-A11Y-03 | Results shall never rely on audio; all feedback shall be visual and, on mobile, optionally haptic. | M |
| NFR-A11Y-04 | Deaf users shall take part in usability testing at every milestone; a usability study with at least 12 Deaf participants shall precede v1.0. | M |

### 7.5 Fairness and robustness

| ID | Requirement | Target | Priority |
| --- | --- | --- | --- |
| NFR-FAIR-01 | Top-1 accuracy gap between any two reported subgroups (age band, gender, region, handedness, skin tone on Monk scale, native vs non-native signer) | ≤ 5 percentage points | M |
| NFR-FAIR-02 | Test set shall include at least 30 signers with balanced demographic coverage and documented recording conditions. | ≥ 30 signers | M |
| NFR-ROB-01 | Accuracy under defined perturbations (low light, motion blur, partial occlusion, camera angle ±30°) shall be reported in the model card. | Reported | M |

### 7.6 Reliability, maintainability and security

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-REL-01 | The SDK shall degrade gracefully: on any model or backend failure it returns a typed error and never crashes the host app. | M |
| NFR-REL-02 | Results shall be deterministic for the same input and model version on the same platform. | S |
| NFR-REL-03 | Self-hosted service shall target 99.5% monthly availability in the reference deployment and expose health and metrics endpoints (OpenTelemetry). | S |
| NFR-MNT-01 | Public APIs follow semantic versioning; a breaking change requires a major version and at least 6 months of deprecation notice. | M |
| NFR-MNT-02 | Unit test coverage ≥ 80% for SDK and preprocessing code; every model release passes a regression gate of no more than 1 point loss on any section-11 metric. | M |
| NFR-SEC-01 | Releases shall be signed, ship with an SBOM (SPDX or CycloneDX), and meet OpenSSF Scorecard ≥ 7. | M |
| NFR-SEC-02 | Model files shall be loaded from verified hashes; no remote code execution in model loading (safe formats such as TFLite, ONNX, safetensors). | M |

### 7.7 Openness and licensing

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-LIC-01 | Source code shall be released under Apache License 2.0 (explicit patent grant suits commercial integrators). | M |
| NFR-LIC-02 | Model weights intended for commercial use shall be trained only on data whose licence allows commercial use; models trained on non-commercial data (for example CC BY-NC-SA) shall be released separately and labelled non-commercial. | M |
| NFR-LIC-03 | Project-collected data shall be released under CC BY 4.0 (landmarks) with video access governed by the consent scope signers chose. | S |

## 8. Data strategy and licensing

Existing FinSL resources are valuable for research but carry non-commercial licences, so a commercially usable v1.0 depends on a new, consent-based FinSL collection, combined with pretraining on openly licensed data from other sign languages.

### 8.1 Inventory of FinSL resources

| Resource | Content | Licence / access | Commercial use | Planned use |
| --- | --- | --- | --- | --- |
| [Corpus of Finnish Sign Language (CFinSL)](https://www.sign-lang.uni-hamburg.de/lr/compendium/corpus/cfinsl.html), Univ. of Jyväskylä, 2013–2018 | About 91 h recorded from 104 signers (92 FinSL, 12 FinSSL), 7 HD cameras; 15.25 h annotated with ID-glosses and fingerspelling codes (107,000 tokens), ELAN format | CC BY-NC-SA 4.0 for the open part; some versions PUB, others RES (application), all flagged as containing personal data ([Kielipankki](https://www.kielipankki.fi/corpora/cfinsl/)) | No | Research models, sign spotting (T3), evaluation of continuous signing, pretraining of non-commercial variant |
| [Suomen Signbank](https://signbank.csc.fi/) | Lexical database for FinSL and FinSSL, citation-form video per sign, glosses, Finnish/Swedish equivalents; about 3,000 signs ([compendium](https://www.sign-lang.uni-hamburg.de/lr/compendium/lex/finnishsignbank.html)) | Videos CC BY-NC-SA 4.0 | No | Authoritative ID-gloss inventory (IDs are facts, usable as identifiers); reference videos for prompts and non-commercial training |
| [Suvi online dictionary](https://www.sign-lang.uni-hamburg.de/lr/compendium/lex/suvi.html), Finnish Association of the Deaf | 1,211 signs with video (2003, updated 2013) | Licence not stated | Unknown, assume no | Vocabulary selection and linking of results, subject to agreement |
| Sign Language Library (viittomakielinenkirjasto.fi), FinSL SignWiki | Open video archive, community wiki dictionary | To be verified per item | Unknown | Candidate source for self-supervised pretraining if licences allow |
| Earlier FinSL vision research (Aalto, JYU, e.g. SLMotion) | Methods and small annotated sets | Per publication | Varies | Literature, baselines |

### 8.2 Transfer-learning sources (other sign languages)

| Dataset | Size | Use |
| --- | --- | --- |
| Google Isolated Sign Language Recognition (Kaggle) / [PopSign ASL v1.0](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html) | 175,023 usable clips, 250 signs, 47 Deaf signers, smartphone selfie camera | Pretraining isolated-sign encoder; same landmark format as MediaPipe |
| Google ASL Fingerspelling (Kaggle) | More than 3 million fingerspelled characters as landmarks ([NVIDIA](https://blogs.nvidia.com/blog/2023/10/23/nvidia-life-kaggle-ai-contest-sign-language-recognition)) | Pretraining fingerspelling encoder; ASL and FinSL alphabets share many handshapes |
| [ASL Citizen](https://arxiv.org/abs/2304.05934v2) | 83,399 videos, 2,731 signs, 52 signers | Pretraining; proven transfer to Icelandic SL |
| [WLASL](https://arxiv.org/abs/1910.11006v2) | 2,000+ words, 100+ signers | Benchmark comparability |
| [OpenHands](https://arxiv.org/pdf/2110.05877) pose datasets | 7 datasets, 6 sign languages, plus 1,129 h Indian SL pose for self-supervision | Multilingual pretraining |

The licence of each transfer dataset shall be verified before use in a commercial model (NFR-LIC-02); this is open question Q3.

### 8.3 New FinSL data collection (FinSL-Open)

The project shall run its own collection, co-organised with the Finnish Association of the Deaf and the University of Jyväskylä, under licences chosen for open and commercial reuse.

| Item | Target for v1.0 |
| --- | --- |
| Signers | ≥ 120 contributors in total, of whom ≥ 30 are held out for test; balanced by region, age band, gender and native or non-native status; Deaf signers paid fairly |
| Fingerspelling | All alphabet letters and digits × all signers, plus ≥ 200 spelled words and names per signer |
| Isolated signs | 500 lexemes × ≥ 30 training signers × 2 repetitions ≈ 30,000 clips, plus 20 frequent signs with ≥ 100 signers |
| Capture | Own smartphones and laptops at home (in-the-wild), plus a smaller studio subset for clean references |
| Annotation | Signbank ID-gloss, sign boundaries, handedness, quality flags; double annotation on 10% with Cohen's κ ≥ 0.8 |
| Consent tiers | (a) landmarks public under CC BY 4.0, (b) video for project training only, (c) video public under CC BY 4.0 — chosen per signer, withdrawable |
| Storage | EU-hosted (for example CSC, Finland), encrypted at rest, access logged |

### 8.4 Vocabulary selection

The 500-sign v1.0 vocabulary shall be chosen by frequency in CFinSL annotations, by need in public-service and health dialogues (validated with deployers), and by coverage for dictionary lookup, then reviewed by Deaf linguists. Minimal pairs and visually similar signs shall be included deliberately so that the benchmark measures fine distinctions.

### 8.5 Splits and data governance

- Splits are by signer, never by clip; the test set is frozen per major version and its videos are not published, to prevent overfitting.
- A data steward role approves every new source against licence and consent scope.
- Datasheets for Datasets documentation accompanies every release.

## 9. System architecture overview

The system is a pose-first, on-device pipeline: video is turned into landmarks on the user's device, small sequence models recognise signs from the landmarks, and only structured results reach the host app.

```mermaid
flowchart LR
  subgraph RT["On-device runtime (SDK)"]
    CAP["Capture + landmarks<br/>MediaPipe Holistic, pluggable backend"] --> PRE["Preprocess + segment<br/>normalise, mask gaps, find sign boundaries"]
    PRE --> REC["Recognisers<br/>fingerspelling (CTC), isolated signs; spotting"]
    REC --> DEC["Decoder + filter<br/>lexicon, vocabulary subset, abstain"]
    DEC --> API["Result API<br/>versioned JSON, confidence, alternatives"]
    API --> HOST["Host app<br/>Web, Android, iOS, Python, kiosk"]
  end
  subgraph OFF["Offline platform (open, reproducible)"]
    COLL["Consent + collection<br/>contributor app, withdrawal, manifests"] --> DATA["Data sources<br/>FinSL-Open, CFinSL, ASL and other SL sets"]
    DATA --> TRAIN["Training<br/>multilingual pretrain, FinSL fine-tune"]
    TRAIN --> EVAL["Evaluation<br/>signer-independent, fairness, robustness"]
    EVAL --> REG["Model registry<br/>signed models, model cards, SBOM"]
    REG --> SVC["Self-hosted service<br/>landmark streams in, on-premise option"]
  end
  REG -- ships signed models --> REC
```

The runtime row is what integrators embed; the offline row is how models are produced. The self-hosted service runs the same models for deployments that cannot run them on the client.

### 9.1 Key architectural decisions

| ID | Decision | Rationale | Alternatives considered |
| --- | --- | --- | --- |
| AD-1 | Landmarks (pose) as the model input, not raw RGB | Small models, privacy (no pixels needed after extraction), proven in Kaggle ASL winners and low-resource transfer; MediaPipe gave the best poses in the [Icelandic study](https://arxiv.org/pdf/2609.25862) | RGB video models (I3D, video transformers): heavier, privacy-sensitive; RGB-pose fusion gives modest gains ([Uni-Sign](https://arxiv.org/pdf/2501.15187v2)), kept as a research option |
| AD-2 | On-device inference by default | GDPR data minimisation, offline use, no server cost for integrators | Cloud API only: rejected as default, offered as self-hosted option |
| AD-3 | Isolated-sign model: 1D temporal convolutions plus transformer encoder over landmark sequences, about 2–8 M parameters | Architecture family that dominated Google's isolated-sign competition under on-device size limits ([2nd place write-up](https://github.com/ffs333/2nd_place_GISLR)); fast on mobile CPUs | ST-GCN / SL-GCN graph models: strong with large data but data-hungry ([Icelandic study](https://arxiv.org/pdf/2609.25862)); evaluated as baselines |
| AD-4 | Fingerspelling model: encoder of the same family with CTC decoding, optional lexicon beam search | Matches speech-style architectures that won the ASL fingerspelling challenge (Squeezeformer, [NVIDIA](https://blogs.nvidia.com/blog/2023/10/23/nvidia-life-kaggle-ai-contest-sign-language-recognition)) | Per-frame classifier as in the reference repo: fails on movement letters and letter transitions |
| AD-5 | Pretrain on ASL and multilingual landmark data, then fine-tune on FinSL with the encoder frozen first | Largest documented gains for low-resource sign languages ([Icelandic study](https://arxiv.org/pdf/2609.25862), [OpenHands](https://arxiv.org/pdf/2110.05877)) | FinSL-only training: insufficient data |
| AD-6 | Training in PyTorch; export to ONNX, TFLite / LiteRT and Core ML | Research ecosystem plus mobile runtimes on all target platforms | TensorFlow end to end as in the reference repo: fewer current research models |
| AD-7 | Vocabulary identities are Suomen Signbank ID-glosses | Aligns with the national annotation standard and corpus work | Own label set: would fragment FinSL resources |

### 9.2 Components

| Component | Responsibility | Technology (proposed) |
| --- | --- | --- |
| Landmark backend | Per-frame pose, hand and face landmarks | MediaPipe Holistic Landmarker; adapter interface |
| Preprocessor | Normalisation, landmark subset, interpolation, hand dominance | Shared C++/Rust core compiled to WASM, Android, iOS, Python |
| Segmenter | Sign start and end detection in live streams | Lightweight temporal model plus heuristics |
| Recognisers | Fingerspelling (CTC), isolated signs, later spotting | ONNX / TFLite / Core ML models, INT8 quantised |
| Decoder and filter | Lexicon beam search, vocabulary subset, calibration (temperature scaling), abstention | Shared core |
| SDKs | Platform bindings, camera handling, UI components | TypeScript, Kotlin, Swift, Python |
| Inference service | Streaming recognition from landmarks | Python/FastAPI or Rust, gRPC and WebSocket, OCI container |
| Data platform | Collection app, consent registry, ELAN importers, manifests | Web app, PostgreSQL, EU object storage |
| Training and evaluation | Pretraining, fine-tuning, metrics, model cards | PyTorch, Hydra configs, MLflow or equivalent tracking |
| Model registry | Versioned, signed artefacts with cards and SBOM | OCI registry or Hugging Face Hub plus Sigstore signatures |

## 10. Integration APIs and SDKs

Integrators get one result schema across four on-device SDKs and a self-hosted streaming service, so an app can move between client and server inference without changing its result handling.

### 10.1 Delivery channels

| Channel | Package | Runs | Primary users |
| --- | --- | --- | --- |
| Web SDK | npm `@finsl/recognizer` (TypeScript, WASM, WebGPU when available) | Browser, on-device | Public-service web forms, dictionaries |
| Android SDK | Maven `fi.finsl:recognizer` (Kotlin) | On-device | Mobile apps |
| iOS SDK | Swift Package `FinSLRecognizer` | On-device | Mobile apps |
| Python package | PyPI `finsl` | Desktop, server, notebooks | Researchers, kiosks, batch processing |
| Inference service | OCI container `finsl-server`, gRPC and WebSocket, OpenAPI for REST | Self-hosted, EU or on-premise | Deployers that need central inference |
| Models | Versioned bundles (ONNX, TFLite, Core ML) with model card and checksum | Any | All |

Package names are placeholders until the project name is fixed (Q8).

### 10.2 Core SDK interface (illustrative, TypeScript)

```typescript
const recognizer = await FinSLRecognizer.create({
  tasks: ["fingerspelling", "isolated"],
  vocabulary: "core-500",            // or a list of Signbank IDs
  minConfidence: 0.6,                // below this: "unknown"
  uploadPolicy: "none"               // "none" | "landmarks-opt-in"
});
recognizer.attach(videoElement);
recognizer.on("result", (r: RecognitionResult) => render(r));
recognizer.on("quality", (q: CaptureQuality) => guide(q));
```

### 10.3 Result schema (v1)

```json
{
  "schema": "finsl.result/1",
  "model": { "id": "finsl-isr-core500", "version": "1.0.0" },
  "task": "isolated",
  "segment": { "start_ms": 1520, "end_ms": 2310 },
  "status": "recognised",
  "candidates": [
    { "sign_id": "signbank:1234", "gloss": "KIITOS",
      "fi": ["kiitos"], "sv": ["tack"], "p": 0.82 },
    { "sign_id": "signbank:5678", "gloss": "OLE-HYVÄ", "p": 0.07 }
  ],
  "quality": { "hands_visible": 0.98, "landmark_conf": 0.91 }
}
```

Fingerspelling results use the same envelope with `"task": "fingerspelling"`, a `text` field, per-character confidences and `partial: true` for streaming hypotheses. Sign IDs and glosses above are examples only.

### 10.4 Service API (self-hosted)

| Endpoint | Protocol | Purpose |
| --- | --- | --- |
| `/v1/stream` | WebSocket or gRPC bidirectional | Send landmark frames (preferred) or encoded video, receive result events |
| `/v1/recognize` | REST POST | Recognise one pre-segmented clip (landmarks or video) |
| `/v1/models` | REST GET | List loaded models, versions, vocabularies |
| `/healthz`, `/metrics` | REST | Liveness, readiness, Prometheus / OpenTelemetry metrics |

The service shall not log payloads by default; authentication is OAuth 2.0 client credentials or mTLS, and deployment templates (Helm, Docker Compose) shall default to EU regions.

### 10.5 Integration guarantees

- Semantic versioning for SDKs, the schema and models separately; old schema versions supported for at least 12 months.
- A reference integration (web form with fingerspelling and a 20-sign service menu) and a dictionary-lookup demo ship with v1.0.
- Time to first result for a new developer following the quick start: under 30 minutes.

## 11. Success metrics and evaluation protocol

v1.0 succeeds when it meets the section-7 quality targets on a frozen signer-independent benchmark and is adopted by real integrators and Deaf users.

### 11.1 Model metrics

| Metric | Definition | Applies to |
| --- | --- | --- |
| Top-1 / top-5 accuracy | Share of test clips whose true sign is first / within the first five | Isolated signs |
| Macro-averaged accuracy | Mean per-sign accuracy, so rare signs count equally | Isolated signs |
| CER | Character edit distance divided by reference length | Fingerspelling |
| Normalised Levenshtein score | 1 − CER, the metric used in Google's ASL fingerspelling challenge, for comparability | Fingerspelling |
| Selective accuracy and coverage | Accuracy on accepted predictions and share accepted at a threshold | Abstention |
| ECE | Expected calibration error over 15 bins | All |
| OOV AUROC | Separation of in-vocabulary from out-of-vocabulary signs by confidence | Isolated signs |
| Subgroup gap | Largest difference in top-1 or CER between reported subgroups | All |
| Latency p50 / p95, fps, model size, energy | Measured on named reference devices | All |

### 11.2 Evaluation protocol

1. Splits are signer-disjoint; the test set (≥ 30 signers) is frozen per major version and evaluated by maintainers, not distributed as video.
2. Every reported number carries a 95% bootstrap confidence interval over signers and comes from at least 3 training seeds.
3. Results are reported on the studio set, the in-the-wild set and each perturbation set (NFR-ROB-01).
4. Baselines are always reported: the reference-repo-style per-frame classifier (static letters), a FinSL-only transformer, and the pretrained and fine-tuned model, so the contribution of transfer learning is visible.
5. Ablations cover landmark subsets (with and without face), pretraining source, and amount of FinSL data per sign.
6. A public leaderboard accepts submissions as code run against the hidden test set.

### 11.3 Product and adoption metrics (12 months after v1.0)

| Metric | Target |
| --- | --- |
| Integrations in production (apps or services) | ≥ 3, at least 1 public-sector |
| Monthly active end users across known integrations | ≥ 500 |
| Task success in dictionary lookup (target sign in top 5), field study with Deaf users | ≥ 85% |
| Deaf-user satisfaction (SUS or equivalent, FinSL-administered) | ≥ 75 / 100 |
| External contributors with merged changes | ≥ 15 |
| Independent reproduction of v1.0 benchmark results | ≥ 1 |
| Signers contributing to FinSL-Open | ≥ 120 |

## 12. Milestones and release plan

Version 1.0 is planned for September 2028, about 21 months from a January 2027 start, assuming a core team of 3–4 full-time equivalents plus partner linguists and paid Deaf contributors.

| Phase | Dates | Deliverables | Gate |
| --- | --- | --- | --- |
| M0 Foundation | Jan – Mar 2027 | Partners, advisory board, governance; DPIA, licence answers (Q2, Q3); collection app, ASL-pretrained baselines | Data and licence plan approved by advisory board |
| M1 Fingerspelling | Apr – Sep 2027 | FinSL-Open wave 1: 60+ signers; fingerspelling alpha, Web SDK preview; signer-disjoint benchmark splits | CER ≤ 15% on dev set; 40+ signers collected |
| M2 Isolated signs | Oct 2027 – Mar 2028 | 300-sign beta, Android SDK beta; collection wave 2: 120+ signers; first Deaf usability round | Top-1 ≥ 70% (300 signs); subgroup gap ≤ 8 points |
| **M3 Version 1.0** | Apr – Sep 2028 | 500 signs + fingerspelling, all SDKs; self-hosted service, frozen benchmark; model cards, SBOM, signed releases | All Must requirements met; Deaf usability study passed |
| v2.0 Scale | Oct 2028 – Sep 2029 | 2,000-sign vocabulary; sign spotting in continuous signing; few-shot custom vocabularies | Spotting targets set at the v1.0 review |
| v3.0 Continuous | 2029 onward (research) | Continuous recognition to glosses; self-supervised FinSL pretraining; groundwork for translation | Research go / no-go on FinSL data volume |

Each phase ends at a gate (right column) reviewed by the maintainers and the Deaf advisory board; a phase that misses its gate is extended, not skipped. Dates are proposals to be confirmed at the M0 gate together with funding (Q7).

## 13. Risks and mitigations

The largest risks are data licensing and data volume; both are mitigated by an early, community-run collection and by transfer learning.

| ID | Risk | Likelihood | Impact | Mitigation | Trigger to act |
| --- | --- | --- | --- | --- | --- |
| R1 | Existing FinSL data (CFinSL, Signbank) is CC BY-NC-SA, blocking commercial models trained on it | High | High | Separate commercial and non-commercial model lines (NFR-LIC-02); FinSL-Open collection; seek written permission or relicensing from rights holders | Before M1 training starts |
| R2 | Too few signers contribute to FinSL-Open (small, ageing community) | Medium | High | Partner with the Finnish Association of the Deaf and Deaf clubs; pay contributors; remote recording from home; recognise contributors publicly | < 40 signers by M1 gate |
| R3 | Transfer from ASL is weaker than expected because FinSL handshapes, locations and mouthings differ | Medium | High | Multilingual pretraining, self-supervised pretraining on unlabelled FinSL video, include face landmarks; scale FinSL data | Fine-tuned model < 10 points above FinSL-only baseline |
| R4 | Accuracy drops on unseen signers, cameras and lighting | High | Medium | In-the-wild collection, augmentation (rotation, scale, speed, landmark noise), robustness reporting | Studio vs wild gap > 8 points |
| R5 | Bias against subgroups (older signers, regional variants, darker skin tones through landmark failures) | Medium | High | Balanced sampling, subgroup reporting gate (NFR-FAIR-01), landmark-quality audit by skin tone | Any subgroup gap > 5 points |
| R6 | Misuse as an interpreter replacement in high-stakes settings | Medium | High | Licence-independent usage policy, model card warnings, deployer guidance, abstention by default | Reports from community or deployers |
| R7 | Community distrust (data extraction without benefit) | Medium | High | Deaf-led advisory board with veto on data use, open results, benefit-sharing (free tools first) | Advisory board concern |
| R8 | Upstream dependency change (MediaPipe API or licence) | Low | Medium | Backend adapter (FR-CAP-06), pinned versions, alternative backend evaluated by M2 | Deprecation notice |
| R9 | Privacy incident in collected video | Low | High | Encryption, access control, DPIA, minimal retention, landmarks-only public release by default | Any incident |
| R10 | Maintainer bandwidth and funding run out after v1.0 | Medium | Medium | Governance model, grants (e.g. Finnish and EU accessibility and language-technology programmes), commercial support partners | Fewer than 2 active maintainers |

## 14. Open questions and assumptions

Where scope was unclear, this draft makes a recommendation and records it here for a decision.

### Open questions

| ID | Question | Recommendation in this draft | Decide by |
| --- | --- | --- | --- |
| Q1 | Which recognition tiers belong in v1.0: fingerspelling, isolated signs, continuous? | Fingerspelling plus 500 isolated signs; spotting in v2.0; continuous as research | M0 gate |
| Q2 | Can CFinSL and Signbank material be used to train commercially usable models, by permission or relicensing? | Assume no; ask JYU and the Finnish Association of the Deaf in M0 | M0 gate |
| Q3 | Which licences apply to the Kaggle ASL datasets, PopSign, ASL Citizen and OpenHands data for commercial weights? | Verify each; use only commercially compatible sets for the commercial model line | M0 gate |
| Q4 | Which platforms are first? | Web and Android first (widest reach for public services), iOS and Python in the same release if capacity allows | M0 gate |
| Q5 | Which reference devices define the latency targets? | One mid-range Android phone (about EUR 300 class, released 2025) and one 2022 laptop | M0 gate |
| Q6 | Is Finland-Swedish Sign Language in scope at any point? | Not in v1.0; design data model for it; revisit with FinSSL community after v1.0 | v1.0 review |
| Q7 | Who funds collection and paid Deaf contributors? | Seek grants and in-kind partners before M1 | M0 gate |
| Q8 | Project name, governance home (foundation, university, association) and trademark | Neutral name, hosted under an open-source foundation or university, Deaf-led advisory board | M0 gate |
| Q9 | Should face landmarks be included by default, given privacy trade-offs? | Yes for the model input (lips, brows, eyes only); full face mesh never leaves the device | M1 gate |
| Q10 | Should the 500-sign vocabulary be domain-focused (public services, health) or general (dictionary)? | Mixed: 300 high-frequency plus 200 service and health signs | M1 gate |

### Assumptions

- An ordinary front-facing RGB camera at 720p and 25–30 fps is available.
- Users sign facing the camera, upper body visible, one signer in frame.
- MediaPipe Holistic stays available under Apache 2.0 on all target platforms.
- Cross-lingual transfer from ASL and other sign languages improves FinSL accuracy, as reported for Icelandic Sign Language.
- Community partners are willing to co-design and co-own data governance.

## 15. References

Sources consulted for this draft, accessed December 2026.

### Sign language recognition systems and research

1. Mehdi, M. *ASL Recognition System* (MIT licence). [github.com/Muhib-Mehdi/ASL-Recognition-System](https://github.com/Muhib-Mehdi/ASL-Recognition-System)
2. Ingimundarson, Þorvaldsdóttir, Müller & Ebling (2026). *Isolated Sign Language Recognition for Icelandic Sign Language: Experiments in a Low-resource Setting.* [arXiv:2609.25862](https://arxiv.org/pdf/2609.25862)
3. Selvaraj, NC, Kumar & Khapra (2021). *OpenHands: Making Sign Language Recognition Accessible with Pose-based Pretrained Models across Languages.* [arXiv:2110.05877](https://arxiv.org/pdf/2110.05877)
4. Li, Zhou, Zhao, Wu, Hu & Li. *Uni-Sign: Toward Unified Sign Language Understanding at Scale.* [arXiv:2501.15187](https://arxiv.org/pdf/2501.15187v2)
5. Desai et al. (2023). *ASL Citizen: A Community-Sourced Dataset for Advancing Isolated Sign Language Recognition.* NeurIPS Datasets and Benchmarks. [arXiv:2304.05934](https://arxiv.org/abs/2304.05934v2)
6. Starner et al. (2023). *PopSign ASL v1.0: An Isolated American Sign Language Dataset Collected via Smartphones.* NeurIPS Datasets and Benchmarks. [Proceedings](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html)
7. Li, Rodriguez, Yu & Li (2020). *Word-level Deep Sign Language Recognition from Video: A New Large-scale Dataset and Methods Comparison.* WACV. [arXiv:1910.11006](https://arxiv.org/abs/1910.11006v2)
8. *2nd place solution, Google Isolated Sign Language Recognition* (Kaggle). [github.com/ffs333/2nd\_place\_GISLR](https://github.com/ffs333/2nd_place_GISLR)
9. NVIDIA (2023). *Reading the Signs: NVIDIAN Wins Kaggle AI Contest for Sign Language Recognition* (ASL fingerspelling). [blogs.nvidia.com](https://blogs.nvidia.com/blog/2023/10/23/nvidia-life-kaggle-ai-contest-sign-language-recognition)
10. Google. *MediaPipe Holistic Landmarker guide.* [developers.google.com](https://developers.google.com/edge/mediapipe/solutions/vision/holistic_landmarker)
11. Holmes, Rushe & Ventresque (2024). *The Key Points: Using Feature Importance to Identify Shortcomings in Sign Language Recognition Models.* LREC-COLING. [ACL Anthology](https://aclanthology.org/2024.lrec-main.1387.pdf)
12. Van Eynde, M. (2024). *Advancing Accessibility with AI: A Deep Learning Model for Recognizing Finnish Sign Language.* JAMK thesis. [Theseus](https://theseus.fi:443/handle/10024/877716)

### Finnish Sign Language resources and context

13. *Corpus of Finnish Sign Language (CFinSL)*, Sign Language Dataset Compendium. [sign-lang.uni-hamburg.de](https://www.sign-lang.uni-hamburg.de/lr/compendium/corpus/cfinsl.html)
14. Language Bank of Finland. *Corpus of Finnish Sign Language.* [kielipankki.fi/corpora/cfinsl](https://www.kielipankki.fi/corpora/cfinsl/)
15. *Suomen Signbank.* [signbank.csc.fi](https://signbank.csc.fi/); compendium entry [Finnish Signbank](https://www.sign-lang.uni-hamburg.de/lr/compendium/lex/finnishsignbank.html)
16. *Suvi online dictionary*, Sign Language Dataset Compendium. [sign-lang.uni-hamburg.de](https://www.sign-lang.uni-hamburg.de/lr/compendium/lex/suvi.html)
17. Finnish Association of the Deaf. *UNESCO Survey of World Languages: Finnish Sign Language.* [kuurojenliitto.fi](https://kuurojenliitto.fi/wp-content/uploads/2019/05/Unesco_Survey_of_World_Languages_FinSL_211218..pdf)
18. *Finnish Sign Language*, Wikipedia. [en.wikipedia.org](https://en.wikipedia.org/wiki/Finnish_Sign_Language)

### Law, standards and policy

19. *Sign Language Act 359/2015* (Finland). [finlex.fi](https://www.finlex.fi/en/legislation/translations/2015/eng/359)
20. EU AI Act, *Annex III: High-risk AI systems.* [AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3)
21. Regulation (EU) 2016/679, General Data Protection Regulation (arts. 6, 9, 35).
22. Act on the Provision of Digital Services 306/2019 (Finland); Directive (EU) 2016/2102 on web accessibility; EN 301 549; W3C WCAG 2.2.
23. ISO/IEC/IEEE 29148:2018, *Systems and software engineering — Life cycle processes — Requirements engineering.*
24. Gebru et al., *Datasheets for Datasets*; Mitchell et al., *Model Cards for Model Reporting* (documentation practices adopted in FR-EVA-02 and section 8.5).
