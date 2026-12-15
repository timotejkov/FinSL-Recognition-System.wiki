# FinSL Recognition System — Product Requirements Document

Version 0.14 · 2026-12-15

## 0. Document control

This PRD defines version 1.0 of an open-source recognition engine for Finnish Sign Language (FinSL, *suomalainen viittomakieli*). Requirements use "shall" (mandatory), "should" (recommended) and "may" (optional), and carry a stable ID and a priority: M (Must), S (Should), C (Could) or W (Won't in v1.0), following the conventions of ISO/IEC/IEEE 29148:2018.

| Field | Value |
| --- | --- |
| Document | FinSL Recognition System, Product Requirements Document |
| Version | 0.14 |
| Licence of this document | CC BY 4.0 |

### Glossary

| Term | Meaning |
| --- | --- |
| FinSL | Finnish Sign Language, the national sign language of Finland (ISO 639-3: fse) |
| ID-gloss | A unique written label for a sign, used in corpus annotation and in Suomen Signbank |
| Sign, variant | Signbank lists some signs under several ID-glosses that share the Finnish word and differ in a form tag in parentheses, for example KATSOA(O_eteen) and KATSOA(O_taakse). These are variants of one sign. In this document a sign is the word, written as the ID-gloss without its form tag, and its ID-glosses are its variants. ID-glosses that share the word but which Suomen Signbank translates differently are separate signs, for example PÄÄ(G) "remember" beside PÄÄ(B) "head"; this is decided name by name |
| Token | One occurrence of a sign in corpus video |
| Lexical sign | A sign with a fixed form and meaning, as listed in a dictionary; pointing, depicting signs and gestures are not lexical signs |
| Citation form | A sign produced on its own, as shown in a dictionary |
| Isolated sign | One sign made on its own, with a pause before and after |
| Fingerspelling | Spelling a written word letter by letter with the manual alphabet |
| Sign spotting | Locating known signs inside continuous signing |
| Landmarks | Keypoints of body, hands and face extracted from video |
| First-guess accuracy (top-1) | Share of test items whose true label is the highest-ranked result |
| Top-5 accuracy | Share of test items whose true label is among the five highest-ranked results |
| Cross-validation by signer | Repeated training and testing in which all clips of a signer are either in training or in testing, never both |

## 1. Overview and problem statement

No open-source recognition engine exists for Finnish Sign Language. FinSL is recognised in the [Sign Language Act 359/2015](https://www.finlex.fi/en/legislation/translations/2015/eng/359) and has about 3,000 deaf, hard-of-hearing and deafblind users, about 5,500 with hearing family members ([Finnish Association of the Deaf](https://kuurojenliitto.fi/wp-content/uploads/2019/05/Unesco_Survey_of_World_Languages_FinSL_211218..pdf)). It is a low-resource language for machine learning: its largest annotated corpus holds about 14 hours of video.

**Starting points.**

- The reference project, [ASL-Recognition-System](https://github.com/Muhib-Mehdi/ASL-Recognition-System) (MIT licence), classifies 26 static ASL letters. It takes MediaPipe's 21 hand landmarks per frame as a 42-value vector, feeds a 3-layer dense network (128-64-32) exported to TensorFlow Lite, and reports 96.8% test accuracy on about 22,000 self-recorded samples. Its roadmap lists dynamic signs and word-level recognition as future work.
- A per-frame hand classifier cannot recognise signs defined by movement, two hands, location on the body or mouthing, which FinSL signs are.
- Signs are recognised at scale with sequence models over landmarks, trained on many signers: [PopSign ASL](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html) (175,023 clips, 250 signs, 47 signers) and [ASL Citizen](https://arxiv.org/abs/2304.05934v2) (83,399 clips, 2,731 signs, 52 signers).
- The closest published case to FinSL is Icelandic Sign Language: a landmark model pretrained on ASL Citizen and fine-tuned on 1,845 Icelandic clips reached 47.9% top-1 accuracy over 117 signs, up from 23.9% without pretraining ([Ingimundarson et al., 2026](https://arxiv.org/pdf/2609.25862)).
- For FinSL, the [S-pot benchmark](https://research.cs.aalto.fi/cbir/data/s-pot/) (2014) provides over 5,500 dictionary video clips with sign positions marked by a native signer, for sign spotting. A 2024 thesis trained an image classifier for static alphabet handshapes ([Van Eynde](https://theseus.fi:443/handle/10024/877716)). No reusable recognition engine or trained model has been published.

**Problem statement.** There is no reusable, open-source engine that turns FinSL signs captured by an ordinary camera into structured output with measured accuracy. Building one requires (1) training data derived from the existing FinSL corpus and dictionaries, (2) models that transfer from high-resource sign languages, (3) a test that measures accuracy on signers and recording conditions absent from training, and (4) a stable library interface and portable model files that applications can build on.

## 2. Goals and non-goals

Version 1.0 delivers an engine that recognises isolated FinSL signs and single fingerspelled letters, with trained models, a training and evaluation pipeline and a demo application.

### Goals

| ID | Goal | Measured by |
| --- | --- | --- |
| G1 | Recognise isolated FinSL signs from a vocabulary of at least 30 signs, with 100 as the target, at the accuracy in section 7.1 | Share of accepted results that are correct, and share of signs accepted, on the live test set |
| G2 | Recognise single letters of the FinSL manual alphabet | Letter accuracy on the live test set |
| G3 | Run in real time on the minimum hardware in section 7.2 | Response time, frame rate |
| G4 | Be embeddable: a Python library with a stable API, and exported model files with test vectors | Export parity tests |
| G5 | State reliability: accuracy per signer, a confidence value with every result, and "unknown" instead of a low-confidence guess | Per-signer results, share of wrong results accepted |
| G6 | Be open: code under Apache 2.0, model weights under the terms their training data allows | Licence inventory |
| G7 | Be reproducible: every published number can be regenerated from tagged code, data manifests and seeds | Re-run from a tag |

### Non-goals for version 1.0

- **Application and service integration.** User interfaces, platform SDKs (Web, Android, iOS) and hosted services are built later on the library and exported models.
- **Continuous signing.** Sign spotting, fingerspelled words, continuous recognition and translation into Finnish are later tiers (section 5).
- **New training data collection.** FinSL sign models are trained on existing corpora and dictionaries. Recording is limited to a live test set and letter samples (section 8.5).
- **Commercially usable models.** All existing FinSL data is licensed for non-commercial use, and models trained on it are released under CC BY-NC-SA 4.0 (NFR-LIC-02).
- **Sign generation or avatars.**
- **Finland-Swedish Sign Language** and **tactile signing.**
- **Identifying or profiling people.** No signer identification, emotion recognition or inference of personal characteristics.
- **Specialised hardware.** An ordinary RGB camera is the only sensor.

## 3. Users and stakeholders

The engine is used directly by developers and researchers; FinSL signers are the people whose language it models.

| Stakeholder | Interest | Role |
| --- | --- | --- |
| Developers integrating recognition into apps, public services and products | Stable API, small models, clear licence terms | Users of the library and models |
| Researchers and ML engineers | Reproducible baselines, extensibility | Users of the training and evaluation pipeline |
| FinSL signers | Accurate modelling of their language; proper use of their recordings | Signers in the corpus; signers who record the live test set |
| University of Jyväskylä and the Language Bank of Finland | Use of CFinSL and Suomen Signbank within their terms | Data owner and distributor |
| Finnish Association of the Deaf (Kuurojen Liitto) | Use of the Suvi dictionary and S-pot within its terms | Data owner |
| Maintainer | A buildable, testable product | Develops, tests and releases |

### Personas

**Sanna, 29, mobile developer.** Wants to prototype FinSL input in an app: one call to start recognition, a confidence value she can threshold, a model file she can run on a phone, and a clear statement of what the licence allows.

**Dr. Laine, researcher in sign language technology.** Needs a reproducible FinSL baseline with signer-separated evaluation, and a pipeline she can retrain with more data.

**Aino, 34, Deaf, native FinSL signer.** Tries the demo application and expects the model card to say whose signing the models learned from and where recognition fails.

## 4. Use cases and user stories

Seven use cases define v1.0; three later ones set the direction.

| ID | Use case | Primary actor | Release |
| --- | --- | --- | --- |
| UC1 | Recognise an isolated sign from a live camera or a video clip and return ranked candidates with confidence | Developer | v1.0 |
| UC2 | Recognise within a subset of signs chosen by the caller, returning "unknown" for anything else | Developer | v1.0 |
| UC3 | Recognise a single fingerspelled letter | Developer | v1.0 |
| UC4 | Try recognition live with a webcam in the demo application | Developer, signer | v1.0 |
| UC5 | Export trained models and verify that the export matches the trained model | Developer | v1.0 |
| UC6 | Train, fine-tune and evaluate models | Researcher | v1.0 |
| UC7 | Import corpus and dictionary data into the training format | Researcher | v1.0 |
| UC8 | Spot known signs in continuous signing | Researcher | v2.0 |
| UC9 | Recognise fingerspelled words | Developer | v2.0 |
| UC10 | Recognise continuous signing as a sequence of signs | Researcher | Research |

### User stories

- As a **developer**, I want to pass camera frames to one recogniser object and receive typed results, so that I can add FinSL recognition to a prototype quickly.
- As a **developer**, I want to restrict recognition to the signs my app uses and get "unknown" for anything else, so that wrong guesses do not trigger wrong actions.
- As a **developer**, I want an exported model file with test vectors, so that I can run the model in another runtime and check that my port is correct.
- As a **researcher**, I want importers that turn CFinSL annotations into labelled clips, so that I can train on the corpus without cutting video by hand.
- As a **researcher**, I want published fold definitions and an evaluation script, so that my results are comparable.

## 5. Scope and recognition tiers

Version 1.0 covers isolated signs and single fingerspelled letters. Sign spotting is the task the corpus data fits best, but it comes second because it builds on the isolated-sign model, and isolated recognition is the capability of the reference project.

| Tier | What it recognises | Existing FinSL data | Feasibility | Release |
| --- | --- | --- | --- | --- |
| T1 Fingerspelled letters | One letter of the FinSL manual alphabet per segment, including Å, Ä, Ö and letters with movement | None labelled. Dictionaries show each letter once | The reference project shows that static letters need only self-recorded samples. Letter samples are recorded with the demo application (section 8.5) | v1.0 |
| T2 Isolated signs | One sign per segment, classified into a vocabulary, with "unknown" | Tokens cut from continuous signing in CFinSL; one or two citation clips per sign in Signbank and Suvi | Landmark models reach 84% top-1 over 250 ASL signs with about 700 clips per sign ([PopSign](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html)), 63% over 2,731 signs with about 30 ([ASL Citizen](https://arxiv.org/abs/2304.05934v2)) and 48% over 117 Icelandic signs with about 16 ([Ingimundarson et al.](https://arxiv.org/pdf/2609.25862)). FinSL data resembles the Icelandic case, so a vocabulary of tens of signs is expected | v1.0 |
| T3 Sign spotting | Known signs located in continuous signing, with times | CFinSL annotations; S-pot | Builds on the T2 model | v2.0 |
| T4 Fingerspelled words | Spelled sequences decoded to text | Fingerspelled tokens in CFinSL, number unknown | The ASL system of this kind was trained on over 3 million spelled characters ([NVIDIA](https://blogs.nvidia.com/blog/2023/10/23/nvidia-life-kaggle-ai-contest-sign-language-recognition)); FinSL has no comparable set | v2.0 |
| T5 Continuous recognition | Sign sequences from natural signing | About 14 hours annotated | Current systems train on about 2,000 hours ([Uni-Sign](https://arxiv.org/pdf/2501.15187v2)) | Research |
| T6 Translation into Finnish | Finnish text | None | Not attempted | Out of scope |

**Linguistic scope.** Models use hand, upper-body and selected face landmarks, because FinSL signs are distinguished by handshape, orientation, location, movement and mouthing. A model class is a Suomen Signbank ID-gloss. ID-glosses that differ only in a form tag are variants of one sign (glossary), unless Suomen Signbank translates them differently, as with PÄÄ(G) "remember" and PÄÄ(B) "head"; this is decided name by name. A result names the sign, and accuracy is measured per sign, so a variant taken for another variant of the same sign is a correct result. Direction verbs are the main case: their direction follows what the signer is talking about.

### 5.1 Relation to the reference project

Version 1.0 has the same parts as the reference [ASL-Recognition-System](https://github.com/Muhib-Mehdi/ASL-Recognition-System): camera input, landmark extraction, a trained model, a training pipeline and a demo application.

| Aspect | Reference ASL project | FinSL v1.0 | Reason for the difference |
| --- | --- | --- | --- |
| Input | Webcam | Webcam or video file | Corpus video is the training source |
| Landmarks | 21 points per hand | Hands, upper body and selected face points | FinSL signs use two hands, body locations and mouthing |
| Model | Dense network per frame, 26 static letters | Sequence model for isolated signs; letter model that also handles letters with movement | Signs are movements, not poses |
| Training data | About 22,000 self-recorded samples | CFinSL tokens and dictionary clips for signs; self-recorded samples for letters | A corpus with many signers exists for signs, none for letters |
| Evaluation | Random split | Signers separated between training and test; live test set | Random splits overstate accuracy for new users |
| Output | Label drawn on the video | Python API with ranked results, confidence and "unknown" | Needed for embedding in applications |
| Deployment | TensorFlow Lite file and desktop app | Python package, ONNX export, demo application | ONNX runs on desktop, mobile and web runtimes |
| Licence | MIT | Apache 2.0 for code; weights under the terms of their training data | Corpus data is non-commercial |

## 6. Functional requirements

Requirements are grouped by pipeline stage. Priorities are M (Must), S (Should), C (Could) and W (Won't in v1.0).

### 6.1 Capture and landmark extraction

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-CAP-01 | The system shall accept live camera frames and video files (MP4, WebM) as input. | M | UC1–UC4 |
| FR-CAP-02 | The system shall extract body, hand and face landmarks from each frame on the local machine, using [MediaPipe Holistic Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/holistic_landmarker) (33 body, 478 face and 21 landmarks per hand). | M | All |
| FR-CAP-03 | The system shall report tracking quality for each frame (hands detected, landmark confidence, signer in frame) to the caller. | M | UC1–UC4 |
| FR-CAP-04 | Recognition shall work equally for left- and right-dominant signers without configuration. | M | UC1–UC4 |
| FR-CAP-05 | Each model bundle shall declare the landmark backend version it was trained with, and the library shall warn when the installed backend differs. | M | UC5 |

### 6.2 Preprocessing

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-PRE-01 | Landmarks shall be normalised for the signer's position in the frame and distance from the camera, relative to the shoulders. | M | All |
| FR-PRE-02 | Missing landmarks shall be marked as missing or interpolated; they shall never be passed to the model as zero coordinates. | M | All |
| FR-PRE-03 | Each model bundle shall define the landmark subset it uses (hands, upper body, lips, eyebrows, eyes). | M | All |
| FR-PRE-04 | Input between 15 and 60 frames per second shall be resampled to the model frame rate using frame timestamps. | M | All |

### 6.3 Isolated sign recognition (T2)

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-ISR-01 | The system shall classify a sign segment into the v1.0 vocabulary (section 8.4). A result names the sign and the variant recognised, the variant identified by its Suomen Signbank ID. | M | UC1, UC2 |
| FR-ISR-02 | The system shall return at least the five highest-ranked candidates, each with a probability. | M | UC1 |
| FR-ISR-03 | The system shall return "unknown" when the highest probability is below a threshold set by the caller. | M | UC1, UC2 |
| FR-ISR-04 | The caller shall be able to restrict recognition to a subset of the vocabulary at runtime, without retraining. | M | UC2 |
| FR-ISR-05 | The system shall accept a video clip or a landmark sequence that holds one sign, given by the caller. | M | UC1, UC2, UC4 |
| FR-ISR-06 | The system shall detect the start and end of a sign automatically from the signer's movement, without a key press and without requiring a particular rest position. | M | UC1, UC4 |
| FR-ISR-07 | Each candidate should carry the sign's Finnish, and where available Swedish, equivalents from Signbank. | S | UC1 |
| FR-ISR-08 | The system may allow new signs to be added from a few examples without full retraining. | C | UC6 |

### 6.4 Fingerspelling (T1, T4)

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-FS-01 | The system shall classify a segment as one letter of the FinSL manual alphabet, including Å, Ä, Ö and letters with movement. | M | UC3 |
| FR-FS-02 | The system shall decode fingerspelled words to text. | W (v2.0) | UC9 |

### 6.5 Sign spotting and continuous recognition (T3, T5)

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-CON-01 | The system shall locate known signs in continuous video and return sign, start time, end time and confidence. | W (v2.0) | UC8 |
| FR-CON-02 | The system shall output sign sequences from continuous signing. | W (research) | UC10 |

### 6.6 Output and integration

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-OUT-01 | All recognisers shall return results in one versioned schema (section 10.3) with model version, model licence, segment times and confidence. | M | UC1–UC3 |
| FR-OUT-02 | A Python package shall provide an API for camera frames and an API for video files, running on CPU with no network access. | M | UC1–UC3 |
| FR-OUT-03 | Each recogniser shall be exported to ONNX, with an automated test that compares the export with the trained model. | M | UC5 |
| FR-OUT-04 | Each model bundle shall include test vectors (landmark sequences with the expected features and results), recorded by the maintainer, so that a port to another runtime can be verified. | M | UC5 |
| FR-OUT-05 | Each recogniser should also be exported to TensorFlow Lite. | S | UC5 |
| FR-OUT-06 | A written specification of preprocessing and result decoding should accompany the test vectors. | S | UC5 |
| FR-OUT-07 | A demo application shall show the webcam image with landmarks drawn on it, the five highest-ranked results with confidence, tracking quality and the frame rate. | M | UC4 |
| FR-OUT-08 | The demo application shall have a capture mode that saves labelled landmark sequences, without video. | M | UC4, UC6 |
| FR-OUT-09 | A command-line tool should recognise video files and write results as JSON Lines. | S | UC6 |

### 6.7 Data, training and evaluation

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-DAT-01 | A corpus importer shall convert CFinSL annotation files (ELAN) and video into labelled sign segments. It shall combine the annotation tiers of both hands, select the camera view of the annotated signer, and use the corpus gloss codes to separate lexical signs from pointing, depicting signs, gestures, numerals and fingerspelling. | M | UC7 |
| FR-DAT-02 | A dictionary importer shall convert Suomen Signbank entries, and entries of other dictionaries where their terms allow, into citation clips linked by Signbank ID, using the access route each owner provides. | M | UC7 |
| FR-DAT-03 | An audit script shall report tokens and signers per sign, the number of fingerspelled tokens, video frame rate and resolution, and the share of lexical-token frames in which the active hands are detected (section 9.3). | M | UC7 |
| FR-DAT-04 | Every training set shall have a manifest that lists, for each clip, its source, source version, licence, signer ID and cross-validation fold. | M | UC6, UC7 |
| FR-DAT-05 | Extracted landmarks shall be cached so that each video is processed once. | M | UC7 |
| FR-TRN-01 | Training shall be reproducible from a tagged commit, a data manifest and a configuration file. | M | UC6 |
| FR-TRN-02 | Training shall support pretraining on other sign languages followed by fine-tuning on FinSL. | M | UC6 |
| FR-EVA-01 | One evaluation command shall compute all metrics in section 11, including results per signer. | M | UC6 |
| FR-EVA-02 | Each released model shall have a model card stating training data, metrics, results per signer, intended use and limitations. | M | UC5, UC6 |
| FR-EVA-03 | The fold definitions and the evaluation script shall be published, so that anyone with the same corpus access can reproduce the corpus results. | M | UC6 |

## 7. Non-functional requirements

Version 1.0 must recognise signs from people and cameras absent from its training data, respond within one second on the minimum hardware, process video locally, and respect the licences of its training data.

### 7.1 Accuracy

Accuracy is measured under two conditions, and only the first decides a release.

- **Live test set.** Fluent signers who appear in no training data sign each vocabulary sign and each letter at a webcam (section 8.5). This is the intended use.
- **Corpus cross-validation.** Cross-validation by signer on CFinSL tokens. These are signs cut from continuous signing, so the results guide development but do not show how the engine performs in its intended use.

| ID | Requirement | Test condition | Criterion | Basis | Priority |
| --- | --- | --- | --- | --- | --- |
| NFR-ACC-01 | Isolated sign, with "unknown" below a confidence threshold fixed before the test (FR-ISR-03): share of accepted results whose first-ranked sign is the signed sign, and share of signed signs accepted | Live test set, whole v1.0 vocabulary; the first segment found by automatic detection (FR-ISR-06) is the result | ≥ 95% correct among accepted; ≥ 90% of signs accepted | A caller acts on the first result. Assumption: an application acting on signs may act wrongly once in 20 results and ask for a repeat once in 10 | M |
| NFR-ACC-02 | Subset chosen by the caller, with "unknown": share of signed in-subset signs accepted; share of accepted in-subset signs whose first-ranked sign is the signed sign; share of signed signs outside the subset wrongly accepted | Live test set; mean over 20 random subsets of 20 signs, with the remaining vocabulary signs presented as input outside the subset; the first segment found by automatic detection (FR-ISR-06) is the result | ≥ 90% of in-subset signs accepted; ≥ 95% correct among accepted in-subset signs; ≤ 5% of outside signs accepted | As NFR-ACC-01 for the signs an application listens for. The limit on outside signs is stated separately so that the requirement does not depend on how many other signs the vocabulary holds. Assumption: an application may act on one in 20 signs it does not listen for | M |
| NFR-ACC-03 | Fingerspelled letter: the signed letter is the highest-ranked result | Live test set | ≥ 95% | The reference project reports 96.8% for static ASL letters | M |
| NFR-ACC-04 | First-guess (top-1) and top-5 accuracy without a threshold | Both conditions | Reported | Comparison with published results; top-5 describes a caller that offers the user a list of candidates (FR-ISR-02) | M |
| NFR-ACC-05 | Calibration error of the confidence value, and separation of vocabulary signs from other signs by confidence | Live test set | Reported | A caller needs both to choose a threshold | S |
| NFR-ACC-06 | Automatic start and end detection (FR-ISR-06): share of signs detected as exactly one segment | Live test set, signs made one at a time | ≥ 95% | Assumption: one missed or split sign in 20 | M |

**Vocabulary rule.** Candidate signs are ranked by token count before any testing (section 8.4). The v1.0 vocabulary is the first N signs of that ranking, with N the largest value for which NFR-ACC-01 and NFR-ACC-02 hold. N starts from the estimate given by corpus cross-validation and is reduced in steps of 10 until both criteria hold on the live test set; the model card states the steps taken. A vocabulary under 30 signs is not released as v1.0.

### 7.2 Performance and hardware

Performance requirements are verified on a machine that meets the minimum hardware and does not exceed it in CPU class.

| Component | Minimum for running the library and demo application |
| --- | --- |
| CPU | 64-bit, 4 physical cores: x86-64 with AVX2 (Intel Core i5 8th generation, AMD Ryzen 5 3000 series, or newer) or ARM64 (Apple M1 or newer) |
| GPU | None required |
| Memory | 8 GB |
| Camera | RGB webcam, 1280 × 720 pixels at 30 frames per second |
| Storage | 1 GB free |
| Operating system | Windows 10 or 11, macOS 12 or later, or Ubuntu 22.04 or later, 64-bit |
| Software | Python 3.10 to 3.12 |

Training and evaluation (UC6, UC7) require one CUDA-capable GPU with 24 GB of memory, 32 GB of system memory, and storage for the corpus video and landmark cache; the audit records the size.

| ID | Requirement | Criterion | Basis | Priority |
| --- | --- | --- | --- | --- |
| NFR-PERF-01 | Time from the end of a sign (last frame of the sign) to the result, 95th percentile | ≤ 1 s | One second is the limit for keeping a user's flow of thought uninterrupted ([Nielsen](https://www.nngroup.com/articles/response-times-3-important-limits/)) | M |
| NFR-PERF-02 | Sustained frame rate of landmark extraction and recognition together | ≥ 20 frames per second | Assumption: close enough to the model frame rate that resampling loses little; accuracy at lower rates is reported under NFR-ROB-02 | M |
| NFR-PERF-03 | Size of each recogniser's model file | ≤ 20 MB | Assumption: small enough to bundle in a mobile application later | M |
| NFR-PERF-04 | Peak memory of the Python process | ≤ 2 GB | Leaves room for other applications in 8 GB | S |

### 7.3 Privacy and data protection

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-PRIV-01 | The library and demo application shall process video locally, make no network calls during recognition, and collect no telemetry. | M |
| NFR-PRIV-02 | Corpus video and landmarks derived from it are personal data. They shall be processed under the Language Bank of Finland's terms for each resource, stored privately, and not redistributed. | M |
| NFR-PRIV-03 | Before corpus data is downloaded, a public privacy notice for the project shall be published, and its link and the project title submitted to the Language Bank of Finland. The Language Bank requires this of users of every resource that contains personal data, the public narratives included, and the GDPR applies to processing video of identifiable signers. | M |
| NFR-PRIV-04 | Live test set recordings and letter recordings shall be made only with each person's consent given on screen before the recording; both are stored as landmarks without video and not published. | M |
| NFR-PRIV-05 | Released model bundles shall contain no corpus video and no corpus landmarks. | M |
| NFR-PRIV-06 | Model cards shall state intended use, limitations and uses the models are not suited for: identifying people, recognising emotion, and decisions about people without human review. | M |

### 7.4 Robustness and reporting per signer

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-ROB-01 | Accuracy shall be reported for each test signer and each cross-validation fold in every model card. | M |
| NFR-ROB-02 | Accuracy under simulated degradation (lower frame rate, lower resolution, landmark noise, part of the body hidden) should be reported. | S |
| NFR-ROB-03 | The share of frames in which hand landmarks were not found should be reported for each test signer. | S |

### 7.5 Reliability, maintainability and security

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-REL-01 | On a model or backend failure the library shall return a typed error and shall not terminate the calling process. | M |
| NFR-REL-02 | Results should be identical for the same input, model version and platform. | S |
| NFR-REL-03 | The ONNX export shall return the same highest-ranked result as the trained model on at least 99.5% of test clips, without quantisation. | M |
| NFR-REL-04 | The criteria in section 7.1 shall be measured with the exported model that is released. | M |
| NFR-MNT-01 | Public APIs shall follow semantic versioning; a breaking change requires a new major version. | M |
| NFR-MNT-02 | Preprocessing and result decoding shall be tested against the test vectors on every change. | M |
| NFR-SEC-01 | Release files shall carry SHA-256 checksums, and the library shall verify a model file's checksum before loading it. | M |
| NFR-SEC-02 | Models shall be distributed only in formats that cannot execute code when loaded (ONNX, TensorFlow Lite, safetensors). | M |

### 7.6 Licensing

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-LIC-01 | Source code shall be released under the Apache License 2.0. | M |
| NFR-LIC-02 | Model weights shall be released under terms compatible with their training data; weights trained on CC BY-NC-SA material shall be released under CC BY-NC-SA 4.0. | M |
| NFR-LIC-03 | Data available only for research under individual access rights shall not be used for released weights without the rights holder's written agreement. | M |
| NFR-LIC-04 | Each model bundle shall state its licence and whether commercial use is allowed in its metadata, and the library shall expose both at runtime. | M |
| NFR-LIC-05 | The repository shall hold an inventory of the licences of all dependencies and data sources. | M |

## 8. Data

Sign models are trained on existing FinSL resources: the public CFinSL narratives are the main source, dictionary clips add citation forms, and ASL datasets provide pretraining. New recording is limited to a live test set and letter samples. All FinSL sources are licensed for non-commercial use, so v1.0 weights are non-commercial.

### 8.1 FinSL resources

| Resource | Content | Access and licence | Use in v1.0 |
| --- | --- | --- | --- |
| CFinSL part 1, University of Jyväskylä ([Salonen et al., 2020](https://www.sign-lang.uni-hamburg.de/lrec/pub/20004.pdf)) | 21 signers recorded in 2014, about 14 hours: narratives (about 5 hours; retellings of comic strips, film clips and picture books) and conversations (about 9 hours). Over 107,000 tokens with ID-glosses linked to Signbank; gloss codes mark fingerspelling, pointing, depicting signs, gestures and numerals | Narratives: public, CC BY-NC-SA 4.0. Conversations: individual access rights for research, with a research plan approved by the university; the user becomes a data controller ([terms](https://www.kielipankki.fi/?p=30565)) | Narratives: main training source. Conversations: not used, because the published terms do not cover the release of models trained on them |
| CFinSL part 2 ([Language Bank of Finland, 2024](https://www.kielipankki.fi/news/new-resource-cfinsl-p2-and-license-updates)) | 12 further signers; narratives and conversations | Narratives public, conversations restricted, as in part 1 | Narratives, after the audit confirms their annotation |
| CFinSL part 3 (Language Bank of Finland, 2025) | 12 further signers; narratives and conversations, without annotations | Narratives public, conversations restricted | Not used in v1.0: without annotations it provides no labelled signs |
| [Suomen Signbank](https://signbank.csc.fi/) | About 3,000 signs with citation video, ID-gloss and Finnish and Swedish equivalents ([compendium](https://www.sign-lang.uni-hamburg.de/lr/compendium/lex/finnishsignbank.html)) | Public, CC BY-NC-SA 4.0 | Class IDs and equivalents; one citation clip per sign for training |
| [Suvi dictionary](https://www.sign-lang.uni-hamburg.de/lr/compendium/lex/suvi.html), Finnish Association of the Deaf | About 1,200 signs with citation videos and example sentences | The archived 1998 edition is public under CC BY-NC-SA 4.0 | Citation clips of the archived edition, for testing |
| [S-pot](https://research.cs.aalto.fi/cbir/data/s-pot/) ([Viitaniemi et al., 2014](https://aclanthology.org/L14-1377/)) | 5,539 Suvi video clips with the frames of target signs marked by a native signer | For research, on request from the Finnish Association of the Deaf | Not used in v1.0; benchmark for v2.0 spotting |

The narratives' share of the 107,000 tokens is not published; by duration it is about a third. The corpus project recorded about 91 hours from 104 signers in total ([compendium](https://www.sign-lang.uni-hamburg.de/lr/compendium/corpus/cfinsl.html)); the remainder is not annotated or not published.

### 8.2 Sources from other sign languages

| Dataset | Content | Licence | Use |
| --- | --- | --- | --- |
| Google Isolated Sign Language Recognition (Kaggle), from [PopSign ASL](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html) | 250 ASL signs from 47 signers, distributed as MediaPipe landmarks | CC BY 4.0, commercial use allowed ([PopSign ASL v1.0](https://signdata.cc.gatech.edu/view/datasets/popsign_v1_0/index.html)) | Pretraining the isolated-sign model |
| [ASL Citizen](https://arxiv.org/abs/2304.05934v2) | 83,399 videos of 2,731 ASL signs from 52 signers | [Microsoft Research licence](https://www.microsoft.com/en-us/research/project/asl-citizen/dataset-license/): non-commercial research use, no redistribution of the data; trained weights are not addressed | A second training task of the isolated-sign model, as landmarks. Model cards of weights trained with it state its terms. It is the source used in the Icelandic study |

Landmark files produced with an earlier MediaPipe version shall be mapped to the landmark subset of FR-PRE-03 (section 9.3).

### 8.3 Building the training set

1. **Access.** Publish the privacy notice and submit it to the Language Bank (NFR-PRIV-03), then download the public CFinSL narratives and the Signbank data.
2. **Import.** Convert annotations and video to labelled sign segments (FR-DAT-01) and dictionary entries to citation clips (FR-DAT-02).
3. **Landmarks.** Extract landmarks once from every segment and cache them (FR-DAT-05).
4. **Audit.** Run the audit (FR-DAT-03) and compare its figures with the thresholds in section 9.3.
5. **Negatives.** Keep tokens of signs outside the vocabulary as examples of "unknown".
6. **Letters.** Record letter samples with the capture mode (section 8.5).

### 8.4 Vocabulary

Candidate signs are lexical signs with at least 20 tokens from at least 5 signers in the imported corpus data, ranked by token count; a sign with several variants takes the place of its most frequent variant. Both thresholds are assumptions, revised after the transfer-learning check (section 9.3). The narratives retell the same few stories, so the candidates will centre on the content of those stories and on common everyday signs. The v1.0 vocabulary is taken from this ranking by the rule in section 7.1.

### 8.5 Recorded data

| Set | Who records | Content | Use |
| --- | --- | --- | --- |
| Live test set | At least 3 fluent FinSL signers who appear in no training data; 5 or more intended | Each candidate sign and each letter three times at a webcam meeting section 7.2, in three separate rounds with the signs in a different order in each round, prompted by the Signbank citation video, one sign at a time | Testing only (section 7.1); results are reported per signer and per round as well as pooled |
| Letter samples | At least 5 people other than the test signers, following the FinSL manual alphabet | Each letter repeatedly, with varied hand position and distance; the number of repetitions is set from the letter model's learning curve | Training the letter model |

Both sets are recorded with the capture mode (FR-OUT-08) and stored as landmarks without video (NFR-PRIV-04).

### 8.6 Splits and data governance

- Corpus data is split by signer into 5 cross-validation folds; all tokens of a signer are in one fold.
- Dictionary clips and pretraining data are used for training only.
- The live test set is never used for training or for choosing model settings; its only use besides the release test is the vocabulary rule in section 7.1.
- The vocabulary and its sign IDs are versioned; when Signbank renames or merges an entry, the vocabulary keeps a mapping from the old ID to the new one.
- Nothing enters training without an entry in the manifest (FR-DAT-04).

## 9. System architecture

Video is turned into landmarks on the user's machine, small sequence models recognise signs from the landmarks, and only structured results reach the caller.

```mermaid
flowchart LR
  subgraph RT["Recognition engine (v1.0 deliverable)"]
    CAP["Capture + landmarks<br/>MediaPipe Holistic Landmarker"] --> PRE["Preprocess + segment<br/>normalise, mask gaps, find sign boundaries"]
    PRE --> REC["Recognisers<br/>isolated signs, fingerspelled letters"]
    REC --> DEC["Decoder<br/>vocabulary subset, unknown threshold"]
    DEC --> API["Result API<br/>versioned JSON, ranked results, confidence"]
    API --> HOST["Caller<br/>demo app, CLI, later apps and SDKs"]
  end
  subgraph OFF["Model production (offline)"]
    SRC["Data sources<br/>CFinSL, Signbank, Suvi, S-pot; ASL datasets"] --> IMP["Importers + manifests<br/>corpus and dictionary import, audit, cache"]
    IMP --> TRAIN["Training<br/>ASL pretraining, FinSL fine-tune"]
    TRAIN --> EVAL["Evaluation<br/>live test set, cross-validation by signer"]
    EVAL --> REG["Model registry<br/>versioned models, model cards, checksums"]
    REG --> EXP["Model exports<br/>ONNX files and test vectors"]
  end
  REG -- ships versioned models --> REC
```

The upper row is the engine that v1.0 ships; the lower row is how its models are produced.

### 9.1 Architectural decisions

| ID | Decision | Rationale | Alternative |
| --- | --- | --- | --- |
| AD-1 | Landmarks as the model input, not video pixels | Small models; transfer across recording conditions; the approach of the Kaggle ASL winners and of the [Icelandic study](https://arxiv.org/pdf/2609.25862) | Video models: larger, and more sensitive to the difference between corpus video and webcams |
| AD-2 | Inference on the user's machine | No video leaves the device; works offline; no server to run | Cloud inference: out of scope |
| AD-3 | Isolated-sign model: temporal convolutions followed by a transformer encoder over landmark sequences | The architecture family of the leading entries in Google's isolated-sign competition, which was limited to small on-device models ([2nd place](https://github.com/ffs333/2nd_place_GISLR)) | Graph convolution models: need more data ([Icelandic study](https://arxiv.org/pdf/2609.25862)) |
| AD-4 | Letter model: the same encoder on short hand-landmark sequences | Handles letters with movement, which a per-frame classifier cannot | Per-frame classifier as in the reference project |
| AD-5 | Pretrain on ASL landmark data, then fine-tune on FinSL | Doubled accuracy in the Icelandic study | FinSL-only training: too little data |
| AD-6 | Train in PyTorch and export to ONNX | ONNX Runtime runs on desktop, mobile and web | TensorFlow Lite only, as in the reference project: optional second export |
| AD-7 | Model classes are Suomen Signbank ID-glosses, grouped into signs by their base gloss, name by name (glossary) | The identifiers used by the corpus annotation; variants of one sign are one answer for a caller | A separate label set |

### 9.2 Components

| Component | Responsibility | Technology |
| --- | --- | --- |
| Landmark backend | Body, hand and face landmarks per frame | MediaPipe Holistic Landmarker |
| Preprocessor | Normalisation, landmark subset, resampling, missing landmarks, mirroring for left-dominant signers | Python |
| Segmenter | Sign boundaries found automatically from the landmark stream | Python |
| Recognisers | Isolated signs; letters | PyTorch models exported to ONNX |
| Decoder | Subset restriction, probabilities, "unknown" threshold | Python |
| Library API and command-line tool | Recognition on camera frames and files; result schema | Python package |
| Demo application | Webcam view, landmarks, results, capture mode | Python with OpenCV |
| Data tooling | Corpus and dictionary importers, audit, landmark cache, manifests | Python |
| Training and evaluation | Pretraining, fine-tuning, metrics, model cards | PyTorch, configuration files |

### 9.3 Feasibility checks

Six checks decide whether the plan proceeds as written. The data audit, landmark-quality and landmark-compatibility checks are decided at the M0 gate, the minimum-hardware benchmark and the transfer-learning check at the M1 gate, and the test-signer check at the M2 gate. Thresholds marked \* are assumptions.

| Check | Gate | Measures | Decision |
| --- | --- | --- | --- |
| Data audit | M0 | Lexical signs meeting the section 8.4 thresholds in the public narratives; corpus video frame rate, resolution and camera views | Sets the model frame rate. Fewer than 30 candidate signs: add data from other dictionaries where their terms allow; still fewer than 30: the plan is revised |
| Landmark quality on corpus video | M0 | Share of frames of lexical sign tokens in which every hand that the annotation marks as active is detected | Under 80%\*: test separate hand tracking on cropped video; if that also fails, corpus tokens cannot be used and the plan is revised |
| Minimum-hardware benchmark | M1 | Frame rate and response time of the landmark backend on the minimum hardware | Below NFR-PERF-02: use a lighter backend configuration, or raise the minimum hardware |
| Landmark compatibility | M0 | Landmark points shared by the Holistic Landmarker output and the pretraining landmark files | Fixes the landmark subset of FR-PRE-03 |
| Transfer-learning check | M1 | Cross-validated first-guess accuracy on corpus tokens, and the NFR-ACC-01 measures on dictionary clips of signers outside training, against vocabulary size and tokens per sign, with and without pretraining | Estimates N for the vocabulary rule as the largest N for which NFR-ACC-01 holds on those dictionary clips; revises the section 8.4 thresholds |
| Test signers | M2 | Fluent signers willing to record the live test set | Fewer than 3: the release waits |

## 10. Library API and model artefacts

Version 1.0 is delivered as a Python package and model bundles.

### 10.1 Deliverables

| Deliverable | Contents |
| --- | --- |
| Python package | Recognition API for camera frames and video files, command-line tool, demo application with capture mode |
| Model bundles | ONNX file per recogniser, vocabulary file, model card, licence, checksums, test vectors |
| Training and evaluation pipeline | Importers, audit script, training configurations, evaluation command, fold definitions |
| Documentation | Quick start, API reference, description of preprocessing and result decoding |

### 10.2 Core API (illustrative)

```python
from finsl import Recognizer

rec = Recognizer(
    tasks=["isolated", "letters"],
    vocabulary="core",        # or a list of Signbank IDs
    min_confidence=0.6,       # below this: "unknown"
)
for result in rec.stream(camera=0):    # or rec.recognize_video("clip.mp4")
    print(result.task, result.status, result.candidates[:5])
```

### 10.3 Result schema (version 1)

```json
{
  "schema": "finsl.result/1",
  "model": { "id": "finsl-isolated-core", "version": "1.0.0",
             "license": "CC-BY-NC-SA-4.0", "commercial_use": false,
             "vocabulary": "core@1.0" },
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

Letter results use the same structure with `"task": "letters"` and a letter in place of the sign. `status` is `recognised` or `unknown`. The sign IDs and glosses shown are examples.

### 10.4 Versioning

The package, the result schema, each vocabulary and each model carry their own semantic version. Test vectors are versioned with the model bundle they belong to.

## 11. Evaluation

A release is accepted on the live test set; corpus cross-validation supports development.

### 11.1 Metrics

| Metric | Definition | Applies to |
| --- | --- | --- |
| First-guess (top-1) accuracy | Share of test items whose true label is ranked first | Signs, letters |
| Top-5 accuracy | Share of test items whose true label is ranked within the first five | Signs |
| Accepted-correct share | Share of accepted results (confidence at or above the threshold) whose first-ranked sign is the signed sign (in subset recognition: of accepted in-subset signs) | Signs, subset recognition |
| Outside-accepted share | Share of signed signs outside the subset that are accepted | Subset recognition |
| Acceptance share | Share of signed vocabulary signs (in subset recognition: in-subset signs) that are accepted | Signs, subset recognition |
| Calibration error | Mean gap between confidence and observed accuracy, over 15 confidence bins | Signs, letters |
| Unknown-sign separation | Area under the ROC curve for telling vocabulary signs from other signs by confidence | Signs |
| Single-segment share | Share of signs that automatic detection returns as exactly one segment | Segmentation |
| Response time, frame rate, memory | Measured on the minimum hardware with the released model | All |

### 11.2 Protocol

1. The criteria in section 7.1 are measured on the live test set (section 8.5) with the exported model that is released, and reported pooled, per signer and per round.
2. Development uses 5-fold cross-validation by signer on corpus tokens, reported as the mean and the range over folds.
3. Two baselines are reported with every release: the isolated-sign model trained without pretraining, and a per-frame classifier for letters as in the reference project.
4. Training variation is reported from 3 seeds on cross-validation.
5. Fold definitions and the evaluation script are published; the live test set is not.

## 12. Release plan

Version 1.0 is reached through four phases, each closed by a gate.

| Phase | Deliverables | Gate |
| --- | --- | --- |
| M0 Foundation (phase 0) | CFinSL narratives, Signbank, privacy notice; importers, landmark cache, data audit; data audit, landmark-quality and landmark-compatibility checks; landmark backend benchmarked on available hardware (section 9.3) | Data audit, landmark-quality and landmark-compatibility checks pass; 30+ candidate signs |
| M1 Sign model (phase 1) | ASL pretraining, fine-tuning on CFinSL tokens; dictionary clips added to training; transfer-learning check; minimum-hardware benchmark (section 9.3) | NFR-ACC-01 holds for 30+ signs on dictionary clips of signers outside training; minimum-hardware benchmark passes |
| M2 Live recognition (phase 2) | Library API, demo application, capture mode; live test set and letter samples recorded; letter model; start and end detection | NFR-ACC-01 met on the live test set for 30+ signs |
| **M3 Version 1.0 (phase 3)** | ONNX export, test vectors, parity tests; Python package, model cards; fold definitions and scripts published | All Must criteria met with the released model |
| v2.0 Scale (phase 4) | Sign spotting (CFinSL, S-pot); fingerspelled words, larger vocabulary; platform SDKs (Web, Android, iOS) | Spotting targets set at the v1.0 review |
| v3.0 Continuous (research track) | Continuous recognition of sign sequences; self-supervised FinSL pretraining; groundwork for translation | Research go / no-go on FinSL data volume |

A phase ends when its gate criteria are met. The M0 gate is decided by the data audit, landmark-quality and landmark-compatibility checks and a count of at least 30 candidate signs; the minimum-hardware benchmark and the transfer-learning check are decided at the M1 gate and the test-signer check at the M2 gate. When a check fails, its decision in section 9.3 applies.

## 13. Risks

The largest risks are that corpus data does not transfer to live isolated signs and that the public data supports too few signs.

| ID | Risk | Likelihood | Impact | Mitigation | Trigger |
| --- | --- | --- | --- | --- | --- |
| R2 | Models trained on tokens from continuous signing do not recognise isolated signs at a webcam | High | High | Citation clips in training; augmentation of speed, scale and rest frames; the live test set measures the gap | Live first-guess accuracy more than 15 points below dictionary clips of signers outside training |
| R3 | The public narratives hold too few lexical signs with enough tokens | Medium | High | Data from other dictionaries; lower thresholds; smaller vocabulary | Data audit finds fewer than 30 candidates |
| R4 | Hand landmarks cannot be extracted reliably from corpus video | Medium | High | Landmark-quality check; hand tracking on cropped video | Check below its threshold |
| R5 | Fewer than 3 fluent signers are available for the live test set | Medium | High | Short recording sessions at the signer's own computer | Fewer than 3 at the M2 gate |
| R6 | Pretraining on ASL helps less than in the Icelandic study | Medium | Medium | Compare with and without pretraining in the transfer-learning check; add other sign-language datasets | Gain under 5 points |
| R7 | The minimum hardware cannot sustain 20 frames per second | Medium | Medium | Lighter backend configuration; raise the minimum hardware | Benchmark below NFR-PERF-02 |
| R9 | The owner of a dataset whose licence does not address trained weights objects to released weights | Medium | Medium | Model cards name each such dataset and its terms; the model can be retrained without it, since the licence of the Kaggle data allows release | Notice from the rights holder |
| R10 | Models are used for purposes they are not suited to, such as replacing an interpreter | Medium | Medium | Model cards state intended use and limits (NFR-PRIV-06); "unknown" below the threshold | Reports of such use |
| R11 | Corpus data is copied, shared or kept beyond the terms | Low | High | Private storage; manifest entry for every clip; deletion when access ends | Any incident |
| R12 | MediaPipe changes its API, models or licence | Low | Medium | Pinned versions; backend version declared per model bundle (FR-CAP-05) | New release |
| R13 | One maintainer: progress stops if the maintainer is unavailable | High | Medium | Automated tests and builds; documented pipeline; each phase ends with a usable result | A phase stalls |
| R14 | Signbank IDs change | Medium | Low | Versioned vocabulary with ID mapping (section 8.6) | Signbank update |

## 14. Assumptions

- The signer faces the camera, with the upper body visible and no other person in the frame.
- An isolated sign or letter is made on its own, with a pause before and after.
- The camera and computer meet section 7.2.
- MediaPipe Holistic Landmarker stays available under Apache 2.0.
- The public CFinSL narratives and Suomen Signbank stay available under their current licences.

## 15. References

Accessed December 2026.

### Sign language recognition

- Mehdi, M. *ASL Recognition System.* [github.com/Muhib-Mehdi/ASL-Recognition-System](https://github.com/Muhib-Mehdi/ASL-Recognition-System)
- Ingimundarson, Þorvaldsdóttir, Müller & Ebling (2026). *Isolated Sign Language Recognition for Icelandic Sign Language: Experiments in a Low-resource Setting.* [arXiv:2609.25862](https://arxiv.org/pdf/2609.25862)
- Desai et al. (2023). *ASL Citizen: A Community-Sourced Dataset for Advancing Isolated Sign Language Recognition.* [arXiv:2304.05934](https://arxiv.org/abs/2304.05934v2)
- Starner et al. (2023). *PopSign ASL v1.0: An Isolated American Sign Language Dataset Collected via Smartphones.* [NeurIPS](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html)
- Li et al. *Uni-Sign: Toward Unified Sign Language Understanding at Scale.* [arXiv:2501.15187](https://arxiv.org/pdf/2501.15187v2)
- *2nd place solution, Google Isolated Sign Language Recognition.* [github.com/ffs333/2nd\_place\_GISLR](https://github.com/ffs333/2nd_place_GISLR)
- NVIDIA (2023). *Reading the Signs: NVIDIAN Wins Kaggle AI Contest for Sign Language Recognition.* [blogs.nvidia.com](https://blogs.nvidia.com/blog/2023/10/23/nvidia-life-kaggle-ai-contest-sign-language-recognition)
- Google. *MediaPipe Holistic Landmarker guide.* [developers.google.com](https://developers.google.com/edge/mediapipe/solutions/vision/holistic_landmarker)
- Van Eynde, M. (2024). *Advancing Accessibility with AI: A Deep Learning Model for Recognizing Finnish Sign Language.* [Theseus](https://theseus.fi:443/handle/10024/877716)

### Finnish Sign Language resources

- Salonen, Kronqvist & Jantunen (2020). *The Corpus of Finnish Sign Language.* [LREC sign-lang workshop](https://www.sign-lang.uni-hamburg.de/lrec/pub/20004.pdf)
- Language Bank of Finland. *Corpus of Finnish Sign Language.* [kielipankki.fi/corpora/cfinsl](https://www.kielipankki.fi/corpora/cfinsl/); [part 2 release and licence updates](https://www.kielipankki.fi/news/new-resource-cfinsl-p2-and-license-updates); [part 3 release](https://www.kielipankki.fi/news/new-resource-the-corpus-of-finnish-sign-language-part-3-cfinsl-p3/); [privacy notice instructions](https://www.kielipankki.fi/support/privacy-notice-instructions-for-researchers/); [data protection terms for the conversations](https://www.kielipankki.fi/?p=30565)
- Sign Language Dataset Compendium: [CFinSL](https://www.sign-lang.uni-hamburg.de/lr/compendium/corpus/cfinsl.html), [Finnish Signbank](https://www.sign-lang.uni-hamburg.de/lr/compendium/lex/finnishsignbank.html), [Suvi](https://www.sign-lang.uni-hamburg.de/lr/compendium/lex/suvi.html)
- *Suomen Signbank.* [signbank.csc.fi](https://signbank.csc.fi/)
- Viitaniemi, Jantunen, Savolainen, Karppa & Laaksonen (2014). *S-pot: a benchmark in spotting signs within continuous signing.* [ACL Anthology](https://aclanthology.org/L14-1377/); [data page](https://research.cs.aalto.fi/cbir/data/s-pot/)
- Finnish Association of the Deaf. *UNESCO Survey of World Languages: Finnish Sign Language.* [kuurojenliitto.fi](https://kuurojenliitto.fi/wp-content/uploads/2019/05/Unesco_Survey_of_World_Languages_FinSL_211218..pdf)

### Usability, law and standards

- Hassan, Alonzo, Glasser & Huenerfauth (2021). *Effect of Sign-recognition Performance on the Usability of Sign-language Dictionary Search.* [ACM TACCESS 14(4)](https://par.nsf.gov/servlets/purl/10335687)
- Nielsen, J. *Response Times: The 3 Important Limits.* [nngroup.com](https://www.nngroup.com/articles/response-times-3-important-limits/)
- *Sign Language Act 359/2015* (Finland). [finlex.fi](https://www.finlex.fi/en/legislation/translations/2015/eng/359)
- Regulation (EU) 2016/679, General Data Protection Regulation.
- ISO/IEC/IEEE 29148:2018, *Systems and software engineering — Life cycle processes — Requirements engineering.*
