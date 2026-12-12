# FinSL Recognition System — Product Requirements Document

Version 0.3 (rescoped draft) · 2026-12-12 · Product owner: Timotej

## 0. Document control

This PRD defines version 1.0 of an open-source Finnish Sign Language (FinSL, *suomalainen viittomakieli*) recognition system and the path beyond it. Requirements use "shall" (mandatory), "should" (recommended) and "may" (optional), carry stable IDs, and are prioritised with MoSCoW, following the structure of ISO/IEC/IEEE 29148:2018 for stakeholder and system requirements.

| Field | Value |
| --- | --- |
| Document | FinSL Recognition System, Product Requirements Document |
| Version | 0.3 (rescoped draft) |
| Status | Draft for review |
| Product owner | Timotej |
| Licence of this document | CC BY 4.0 (proposed) |
| Review cycle | At each milestone gate (section 12) |

### Change log

| Version | Date | Change |
| --- | --- | --- |
| 0.3 | 2026-12-12 | Rescoped to the technical core capability, aligned with the reference ASL project; sized for one maintainer; timeline estimates removed; integration-level requirements removed; data plan built on existing corpora instead of new collection; accuracy criteria set from usability (section 16) |
| 0.2 | 2026-12-12 | Seven stakeholder and technical review rounds |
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

**Problem statement.** There is no reusable, openly licensed, measurably reliable engine that turns FinSL signing captured by an ordinary camera into structured, machine-readable output. Building one requires (1) training data built from the existing FinSL corpus and dictionaries, (2) models that transfer knowledge from high-resource sign languages, (3) an evaluation protocol that measures signer-independent, real-world performance and fairness, and (4) a stable library interface and portable model files on which apps, public services and commercial products can later be built.

## 2. Goals and non-goals

Version 1.0 delivers the technical core: a reusable recognition engine for FinSL fingerspelling and a curated vocabulary of isolated signs, with trained models, training and evaluation pipelines and a demo application. Integration into apps and services is a later phase.

### Product goals

| ID | Goal | Measured by |
| --- | --- | --- |
| G1 | Recognise the full FinSL manual alphabet, including Å, Ä, Ö and movement letters, and fingerspelled words | Character error rate (section 11) |
| G2 | Recognise isolated FinSL signs at a usable accuracy (section 7.1), aiming for at least 100 signs in v1.0 and growing as data allows | Signer-independent top-1 and top-5 accuracy |
| G3 | Run in real time on consumer hardware: a laptop webcam on CPU, and exported models small enough for phones | Latency, frame rate, model size |
| G4 | Be embeddable: a Python library with a stable API, and portable model files (ONNX, TFLite) with a documented preprocessing specification so that platform SDKs can be built later | API stability, export parity |
| G5 | Be reliable across signers, cameras and lighting | Per-signer accuracy, calibration, abstention quality |
| G6 | Be open: code under Apache 2.0; model weights, evaluation tools and documentation released under the terms their training data allows | Licence audit passes for every released artefact |
| G7 | Be reproducible: every published number can be regenerated from tagged code, data manifests and seeds | Reproduction by an independent party |

### Non-goals for version 1.0

- **Application and service integration.** User interfaces, fallback flows, interpreter routing, accessibility conformance of end-user products and deployment compliance belong to the products built on the engine, not to the engine.
- **Platform SDKs and inference services.** Web, Android and iOS SDKs and a hosted or self-hosted service are planned for the v2.0 integration phase; v1.0 guarantees exportable models and the specification needed to build them.
- **New data collection campaigns.** v1.0 is trained on existing corpora and dictionaries (section 8); the demo app's capture mode logs landmarks only for small sanity checks, as in the reference project.
- **FinSL-to-Finnish translation.** v1.0 outputs signs and spelled words, not Finnish sentences.
- **Sign generation or avatars.**
- **Finland-Swedish Sign Language.** Excluded from v1.0; the data model allows it as a separate language code later.
- **Tactile and protactile signing.** Not captured by a camera in the same way; stated as a limitation in model cards.
- **Identifying or profiling people.** No signer identification, emotion recognition or inference of protected characteristics.
- **Specialised hardware.** An ordinary RGB camera is the only required input.

## 3. Users and stakeholders

The engine serves developers and researchers directly. Deaf FinSL signers are the people whose language it models and whose corpus recordings it learns from; they benefit through the products later built on it.

| Stakeholder | Interest | Role in the project |
| --- | --- | --- |
| Maintainer (one developer) | A scope one person can build, test and maintain | Builds and maintains everything; product owner |
| Developers who will integrate recognition (apps, public services, commercial products) | Stable API, small models, clear licence terms | Future users of the library and models |
| Researchers and ML engineers | Benchmarks, reproducibility, extensibility | Possible contributors and benchmark users |
| FinSL signers (Deaf, hard of hearing, hearing family members) | Accurate modelling of their language, respectful use of corpus recordings | Their language is modelled; corpus signers' recordings are used under the corpus terms |
| University of Jyväskylä Sign Language Centre and the Language Bank of Finland | CFinSL corpus and Suomen Signbank | Data owners; grant access and are asked about commercial terms |
| Finnish Association of the Deaf (Kuurojen Liitto) | Language rights, the Suvi dictionary | Owner of Suvi; asked for permission to use its videos |

### Personas

**Sanna, 29, mobile developer.** Wants to prototype FinSL input in an app: needs a library with one call to start recognition, calibrated confidence, a small model file she can convert for mobile, and a clear statement of what the licence allows.

**Dr. Laine, researcher in sign language technology.** Needs signer-independent benchmarks, baseline models and reproducible training to publish comparable FinSL results and to extend the vocabulary.

**Aino, 34, Deaf, native FinSL signer.** Tries the demo app and checks whether it recognises everyday signs as she produces them. Expects the model card to say honestly whose signing the models learned from and where recognition fails.

## 4. Use cases and user stories

Seven capability use cases define v1.0; each maps to the requirements in section 6.

| ID | Use case | Primary actor | Recognition tier | Release |
| --- | --- | --- | --- | --- |
| UC1 | Recognise fingerspelled text from a live camera or recorded video | Developer | Fingerspelling | v1.0 |
| UC2 | Recognise an isolated sign and return ranked candidates with confidence | Developer | Isolated | v1.0 |
| UC3 | Recognise within an app-defined closed vocabulary, returning "unknown" for anything else | Developer | Isolated | v1.0 |
| UC4 | Try recognition live with a webcam in the demo application (the counterpart of the reference project's app) | Developer, signer | All | v1.0 |
| UC5 | Export trained models for on-device runtimes and verify that they match the reference implementation | Developer | All | v1.0 |
| UC6 | Train, fine-tune and evaluate models, including adding signs | Researcher | All | v1.0 |
| UC7 | Import corpus and dictionary data (CFinSL, Signbank, Suvi) into the training format | Maintainer, researcher | All | v1.0 |
| UC8 | Spot known signs in continuous signing | Researcher | Spotting | v2.0 |
| UC9 | Recognise continuous signing as gloss sequences | Researcher | Continuous | v3.0 (research) |

### User stories

- As a **developer**, I want to pass camera frames to one recogniser object and receive a typed stream of results, so that I can add FinSL recognition to a prototype in a day.
- As a **developer**, I want to restrict recognition to the signs my app uses and get "unknown" for anything else, so that wrong guesses do not trigger wrong actions.
- As a **developer**, I want ONNX and TFLite files with a preprocessing specification and test vectors, so that I can run the model on a phone and check that my port is correct.
- As a **researcher**, I want a frozen, signer-independent test protocol with a published split definition and evaluation script, so that my results are comparable with others.
- As a **researcher**, I want importers that turn CFinSL annotations into labelled clips, so that I can train on the corpus without cutting video by hand.
- As a **researcher**, I want to add new signs from a few examples and fine-tune, so that the vocabulary can grow without retraining from scratch.

## 5. Scope and recognition tiers

The recommended scope is to ship fingerspelling and isolated-sign recognition first, add sign spotting second, and treat continuous recognition as a research track. This ordering matches data availability, the maturity of published methods, and the use cases with the clearest value.

| Tier | What it recognises | Evidence it is feasible | Main data need | Release |
| --- | --- | --- | --- | --- |
| T1 Fingerspelling | FinSL manual alphabet letters (static and with movement) and spelled sequences, decoded to text | ASL fingerspelling solved at scale with CTC/sequence models in Google's Kaggle challenge ([NVIDIA](https://blogs.nvidia.com/blog/2023/10/23/nvidia-life-kaggle-ai-contest-sign-language-recognition)); reference repo shows static letters with a tiny model | ASL fingerspelling for pretraining; FinSL fingerspelling segments from CFinSL and alphabet videos from Signbank and Suvi | v1.0 |
| T2 Isolated signs | One citation-form sign per segment, classified into a closed vocabulary with an "unknown" option | Pose transformers and 1D-CNN hybrids reach 80%+ top-1 on 250-sign ASL sets ([PopSign](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html), [2nd place GISLR](https://github.com/ffs333/2nd_place_GISLR)); transfer works for low-resource SLs ([Icelandic](https://arxiv.org/pdf/2609.25862)) | CFinSL sign tokens (over 107,000 glossed tokens) plus citation videos from Signbank and Suvi | v1.0 (aim ≥ 100), then as data allows |
| T3 Sign spotting | Known signs located in continuous signing with timestamps | Builds on T2 plus segmentation; CFinSL gloss annotations give natural training data | Gloss-aligned continuous video | v2.0 |
| T4 Continuous recognition | Gloss sequences from natural signing | Unified pretraining such as [Uni-Sign](https://arxiv.org/pdf/2501.15187v2) reaches about 26–27% WER on Chinese SL with about 2,000 hours of video; FinSL has about 15 hours annotated | Hundreds of hours of annotated FinSL | v3.0 research |
| T5 Translation to Finnish | Fluent Finnish text | Not production-ready for any SL with conversational quality | Large parallel corpora | Out of scope |

**Linguistic scope.** The model shall cover the manual channel (handshape, orientation, location, movement, two-handedness) and should use non-manual features (mouth, eyebrows, head) available from face landmarks, because many FinSL minimal pairs differ in mouthing or location rather than handshape. Regional and generational variants of a sign shall be stored as variants of one lexeme where Signbank does so.

### 5.1 Scope compared with the reference project

v1.0 stays in the same layer as the reference [ASL-Recognition-System](https://github.com/Muhib-Mehdi/ASL-Recognition-System): camera in, recognition out, with the model, training pipeline, data tooling and a demo app. It goes further only where FinSL or reliability requires it.

| Aspect | Reference ASL project | FinSL v1.0 | Reason for the difference |
| --- | --- | --- | --- |
| Input | Webcam through OpenCV | Webcam or video file | Files are needed for training and evaluation |
| Landmarks | MediaPipe Hands, 21 points per hand | MediaPipe Holistic: hands, upper body and selected face points | FinSL signs use two hands, body locations and mouthing |
| Model | 3-layer dense network per frame, 26 static letters | Sequence models: CTC fingerspelling (all letters, including movement letters and Å, Ä, Ö) and an isolated-sign classifier for the largest vocabulary that meets the usability criteria | Movement and two-handed signs need temporal models |
| Training | Notebook, about 22,000 self-recorded samples | Reproducible pipeline, ASL pretraining, fine-tuning on CFinSL sign tokens and dictionary videos | Signer-independent accuracy needs many signers; the corpus already has them |
| Evaluation | Random-split accuracy | Signer-independent benchmark with per-signer and robustness reporting | Random splits overstate accuracy on new users |
| Output | Label drawn on the video | Python API with a versioned result schema, top-k and "unknown" | Needed for later embedding |
| Deployment | TFLite file and desktop app | Python package, ONNX and TFLite exports, demo app | Same layer; platform SDKs come later |
| Data collection | Keypoint logging modes in the app | Same capture mode in the demo app; training data comes from existing corpora | Existing corpora give more signers than one person can record |
| Licence | MIT | Apache 2.0 code; data and weights per section 7.6 | Patent grant for commercial integrators |

## 6. Functional requirements

Forty-seven requirements in seven groups define v1.0 behaviour; "M" is Must, "S" Should, "C" Could, "W" Won't for v1.0.

### 6.1 Capture and landmark extraction

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-CAP-01 | The system shall accept live camera frames and pre-recorded video (MP4, WebM) as input. | M | All |
| FR-CAP-02 | The system shall extract per-frame body, hand and face landmarks on-device using a pluggable pose backend; the default backend shall be MediaPipe Holistic Landmarker (33 pose, 478 face, 21 per hand), available for Web, Android, iOS and Python ([docs](https://developers.google.com/edge/mediapipe/solutions/vision/holistic_landmarker)). | M | All |
| FR-CAP-03 | The system shall report per-frame tracking quality (hands detected, landmark confidence, signer in frame) and expose it to the caller. | M | UC1–UC4 |
| FR-CAP-04 | The system shall give real-time guidance when capture conditions are poor (signer too far, hands out of frame, too dark). | S | UC1–UC4 |
| FR-CAP-05 | The system shall handle left- and right-dominant signers by detecting the dominant hand and normalising, without requiring user configuration. | M | All |
| FR-CAP-06 | The landmark backend shall be swappable (for example RTMPose, a future MediaPipe release) behind a versioned landmark schema. | S | UC5, UC6 |
| FR-CAP-07 | Each model bundle shall declare the landmark backend and version it was trained on; the library shall refuse or warn on a mismatch, and backend upgrades shall trigger re-extraction and re-evaluation before release. | M | All |

### 6.2 Preprocessing

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-PRE-01 | Landmarks shall be normalised for translation, scale and signer body proportions (shoulder-width reference) as in the reference project, extended to sequences. | M | All |
| FR-PRE-02 | Missing landmarks shall be interpolated or masked explicitly; the model shall never silently consume zeros as real positions. | M | All |
| FR-PRE-03 | A configurable landmark subset (hands, lips, eyes, eyebrows, upper body) shall be selected for the model to bound compute. | M | All |
| FR-PRE-04 | Sequences shall be resampled to a fixed model frame rate using frame timestamps, so that cameras running between 15 and 60 fps produce equivalent input. | M | All |

### 6.3 Fingerspelling recognition (T1)

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-FS-01 | The system shall recognise every letter of the FinSL manual alphabet, including Å, Ä, Ö and letters that include movement, and digits 0–9. | M | UC1 |
| FR-FS-02 | The system shall decode continuous fingerspelled sequences to text without requiring pauses between letters. | M | UC1 |
| FR-FS-03 | The system shall stream partial hypotheses while spelling continues and finalise on a pause or explicit end. | M | UC1 |
| FR-FS-04 | The decoder should accept an optional lexicon or Finnish character language model (for example names or place names) supplied by the caller. | S | UC1 |
| FR-FS-05 | The API shall return per-character alternatives and confidences so that a calling app can offer correction. | S | UC1 |
| FR-FS-06 | Fingerspelling mode shall request at least 30 fps capture and flag segments where motion blur or frame drops make hand landmarks unreliable. | M | UC1 |

### 6.4 Isolated sign recognition (T2)

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-ISR-01 | The system shall classify a segmented sign into the v1.0 vocabulary of FinSL lexemes (section 8.4), each identified by a stable Suomen Signbank ID where one exists. | M | UC2, UC3 |
| FR-ISR-02 | The system shall return a ranked list of at least the top 5 candidates with calibrated probabilities. | M | UC2 |
| FR-ISR-03 | The system shall return "unknown" (abstain) when confidence is below a configurable threshold or the sign is out of vocabulary. | M | UC2, UC3 |
| FR-ISR-04 | The caller shall be able to restrict the active vocabulary to a subset at runtime without retraining. | M | UC3 |
| FR-ISR-05 | The system shall segment sign boundaries automatically in live use (hands-up / hands-down and motion energy) to the accuracy in NFR-ACC-10, and shall also accept externally segmented clips (push-to-sign). | M | UC2, UC3, UC4 |
| FR-ISR-06 | Each result should carry the lexeme's Finnish (and where available Swedish) equivalents from the vocabulary metadata. | S | UC2 |
| FR-ISR-07 | The system should support adding new signs from few examples (few-shot enrolment via embedding similarity). | C | UC3, UC6 |
| FR-ISR-08 | A verification call should score a clip against one given target sign and its closest confusable signs. | C | UC2 |

### 6.5 Sign spotting and continuous recognition (T3, T4)

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-CON-01 | The system shall locate known signs in continuous video and return gloss, start and end time and confidence. | W (v2.0) | UC8 |
| FR-CON-02 | The system shall output gloss sequences from continuous signing. | W (v3.0) | UC9 |

### 6.6 Output and integration

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-OUT-01 | All recognisers shall emit results in one versioned JSON schema (section 10) with model version, model licence, timestamps and confidence. | M | UC1–UC3 |
| FR-OUT-02 | A Python package shall provide a streaming API for camera frames and a batch API for video files, running on CPU without any network access. | M | UC1–UC3 |
| FR-OUT-03 | Each recogniser shall be exported to ONNX and TFLite (LiteRT), with automated parity tests against the reference implementation. | M | UC5 |
| FR-OUT-04 | A preprocessing and decoding specification with golden test vectors (landmarks in, features and results out) shall be published, so that platform SDKs can be built later without reading the Python source. | M | UC5 |
| FR-OUT-05 | The package shall ship recorded landmark fixtures and a deterministic mock recogniser for testing integrations without a camera or model. | S | UC1–UC3 |
| FR-OUT-06 | A demo application shall show the webcam image with landmark overlay, live fingerspelling and isolated-sign results with top-k and confidence, a mode switch and a frame-rate counter, as the reference project's app does. | M | UC4 |
| FR-OUT-07 | A command-line tool shall recognise video files in batch and write results as JSON Lines. | S | UC6 |

### 6.7 Data, training and evaluation tooling

| ID | Requirement | Priority | Use cases |
| --- | --- | --- | --- |
| FR-DAT-01 | Importers shall convert CFinSL ELAN (.eaf) annotations and video into labelled sign and fingerspelling segments, using ID-gloss time spans. | M | UC6, UC7 |
| FR-DAT-02 | Importers shall fetch Suomen Signbank and, where permitted, Suvi entries (citation video, gloss, Finnish equivalents) and link them by Signbank ID. | M | UC6, UC7 |
| FR-DAT-03 | A data audit script shall count tokens per gloss and distinct signers per gloss, and propose the v1.0 vocabulary from the thresholds in section 8.4. | M | UC6 |
| FR-DAT-04 | Every training set shall have a manifest listing source, corpus version, licence, signer IDs as given by the source, and split assignment. | M | UC6 |
| FR-DAT-05 | Extracted landmarks shall be cached so that each video is processed once; the cache stays private unless the source licence allows sharing. | M | UC6 |
| FR-DAT-06 | The demo app should include a capture mode that logs labelled landmark sequences, as the reference project's logging modes do, for small sanity-check sets. | S | UC4 |
| FR-DAT-07 | Predictions (spotted signs with times and confidence) should be exportable as ELAN tiers for use as draft annotation. | C (v2.0) | UC8 |
| FR-TRN-01 | Training shall be reproducible from a tagged commit, a data manifest and a config file; v1.0 fine-tuning shall fit on a single 24 GB consumer GPU. | M | UC6 |
| FR-TRN-02 | Training shall support pretraining on other sign languages and fine-tuning on FinSL. | M | UC6 |
| FR-EVA-01 | An evaluation harness shall compute all section-11 metrics, including per-signer results, from one command. | M | UC6 |
| FR-EVA-02 | Each released model shall ship with a model card stating data, metrics, per-signer results, intended use and limitations. | M | UC5, UC6 |
| FR-EVA-03 | The split definition (clip lists and signer IDs) and the evaluation script shall be published, so that anyone with access to the same corpus versions can reproduce the numbers. | M | UC6 |
| FR-EVA-04 | Releases should be archived under a persistent identifier (for example a Zenodo DOI), and the repository shall carry a CITATION.cff file. | S | UC6 |

## 7. Non-functional requirements

v1.0 must be accurate for unseen signers, run in real time on a laptop CPU, process video locally, and respect the licences of the data it was trained on.

### 7.1 Accuracy and quality

All targets are signer-independent: test signers never appear in training or validation data, as in the [ASL Citizen](https://arxiv.org/abs/2304.05934v2) protocol.

| ID | Requirement | Use case | Release criterion | Why this level | Priority |
| --- | --- | --- | --- | --- | --- |
| NFR-ACC-01 | Dictionary lookup: the signed sign is within the top 5 results, held-out signers, v1.0 vocabulary | UC2 | ≥ 90% | Satisfaction with sign-dictionary results falls with every rank and drops after the first screen of 6–8 results ([Hassan et al., 2021](https://par.nsf.gov/servlets/purl/10335687)); 5 results fit on one phone screen | M |
| NFR-ACC-02 | Top-1 accuracy, same test set | UC2, UC4 | Reported | For comparison with published work; usability is set by NFR-ACC-01 and NFR-ACC-03 | M |
| NFR-ACC-03 | Closed vocabulary of up to 30 signs chosen by the caller, with abstention: precision of accepted results and coverage | UC3 | ≥ 95% precision at ≥ 90% coverage | An app acting on a sign should act wrongly at most once in 20 accepted signs and ask for a repeat at most once in 10. This level is a design assumption, checked with signers using the demo app (11.2) | M |
| NFR-ACC-04 | Rejection of out-of-vocabulary signs and non-sign movements | UC3 | AUROC ≥ 0.90 | Needed for NFR-ACC-03 when users sign outside the caller's vocabulary | M |
| NFR-ACC-05 | Calibration of reported confidence | UC2, UC3 | ECE ≤ 5% | A confidence threshold only means what it says if confidence is calibrated | M |
| NFR-ACC-06 | Fingerspelled words with a caller-supplied lexicon (for example names or places): the correct word is within the top 3 | UC1 | ≥ 90% | The user picks from a short list, as in dictionary lookup | M |
| NFR-ACC-07 | Fingerspelling character error rate without a lexicon | UC1 | ≤ 20% | In speech transcription, correcting recognised text is faster than typing only below about 30% word error rate ([Gaur et al., 2016](https://www.cs.cmu.edu/~fmetze/interACT/Publications_files/publications/asr_threshold_w4a.pdf)); 20% leaves a margin | S |
| NFR-ACC-08 | Held single letters, as in the reference project | UC1, UC4 | ≥ 95% | The reference project reports 96.8% for static letters | S |
| NFR-ACC-09 | Top 5 on dictionary citation videos (Signbank, Suvi) of signers not in training | UC2 | ≥ 90% | Live users often sign citation forms, which differ from corpus tokens | S |
| NFR-ACC-10 | Automatic sign segmentation (FR-ISR-05) against CFinSL annotation: boundary F1 at ±200 ms | UC2–UC4 | ≥ 0.80 | Below this, live use relies on push-to-sign input | S |

**How the criteria are used.** Each criterion is the level at which a use case becomes usable, not the level the data is expected to reach. The vocabulary size gives way instead: v1.0 ships the largest vocabulary, aiming for at least 100 signs, on which every Must criterion holds for held-out signers. If fewer signs qualify, v1.0 ships fewer signs and says so; the criteria are not lowered. For scale, published signer-independent top-1 results are 63% over 2,731 ASL signs ([ASL Citizen](https://arxiv.org/abs/2304.05934v2)), 84.2% over 250 ASL signs ([PopSign](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html)) and 47.9% over 117 Icelandic signs ([Icelandic study](https://arxiv.org/pdf/2609.25862)), so 90% top 5 from corpus data is demanding and may hold only for a smaller set of frequent signs.

### 7.2 Performance and footprint

| ID | Requirement | Target | Priority |
| --- | --- | --- | --- |
| NFR-PERF-01 | Latency from detected end of a sign to result, p95, Python package on the reference laptop CPU | ≤ 200 ms | M |
| NFR-PERF-02 | Fingerspelling letter display latency in the demo app, p95 | ≤ 300 ms after the letter is formed | S |
| NFR-PERF-03 | Landmark extraction plus recognition frame rate on the reference laptop CPU | ≥ 25 fps | M |
| NFR-PERF-04 | Recognition model size (excluding landmark backend), quantised | ≤ 20 MB per recogniser | M |
| NFR-PERF-05 | Latency and frame rate of the exported TFLite model on a mid-range Android phone, with the benchmark harness | Reported | C |

**Latency budget.** On the reference laptop, per-frame landmark extraction is the dominant cost and must stay under 40 ms to reach 25 fps; the recogniser runs once per segment and, with decoding, must finish within the 200 ms target. The phase 0 benchmark spike (section 9.3) confirms or revises this budget.

### 7.3 Privacy, data protection and legal

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-PRIV-01 | The library and demo app shall process video locally, make no network calls during recognition, and collect no telemetry. | M |
| NFR-PRIV-02 | Corpus and dictionary video, and landmarks derived from it, shall be handled as personal data under each source's terms (for CFinSL, the Language Bank of Finland's data-protection terms): stored privately and encrypted, not redistributed, and deleted when access ends. | M |
| NFR-PRIV-03 | Clips captured with the demo app's capture mode shall be recorded only with the signer's agreement and shall not be published. | M |
| NFR-PRIV-04 | Released model weights and fixtures shall not contain training video or landmarks. | M |
| NFR-PRIV-05 | Model cards shall state intended use, limitations and out-of-scope uses (identification, emotion recognition, high-stakes decisions without a human), so that integrators can meet their own AI Act and accessibility obligations. | M |
| NFR-PRIV-06 | A machine-readable inventory of dependency and data-source licences shall be kept in the repository. | M |

### 7.4 Fairness and robustness

| ID | Requirement | Target | Priority |
| --- | --- | --- | --- |
| NFR-FAIR-01 | Accuracy reported per test signer with 95% bootstrap confidence intervals, and descriptively by any signer attributes the source documents (for example age band or region) | Reported in every model card | M |
| NFR-FAIR-02 | Test signers are never in training; with about 20 annotated signers, development uses signer-grouped cross-validation and release numbers use one frozen held-out group | ≥ 4 held-out signers | M |
| NFR-FAIR-03 | Landmark detection failure rate (hands not found) reported per test signer, because pose failures cause downstream errors | Reported | S |
| NFR-ROB-01 | Accuracy under synthetic perturbations (lower frame rate and resolution, landmark noise, partial occlusion) reported in the model card | Reported | S |

### 7.5 Reliability, maintainability and security

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-REL-01 | The library shall degrade gracefully: on any model or backend failure it returns a typed error and never crashes the calling process. | M |
| NFR-REL-02 | Results shall be deterministic for the same input and model version on the same platform. | S |
| NFR-REL-04 | Exported models shall pass the golden-vector conformance tests (FR-OUT-04): top-1 identical to the Python reference on ≥ 99.5% of test clips. | M |
| NFR-MNT-01 | Public APIs follow semantic versioning; a breaking change requires a major version and a deprecation warning in at least one earlier minor release. | M |
| NFR-MNT-02 | Unit test coverage ≥ 80% for library and preprocessing code; every model release passes a regression gate of no more than 1 point loss on any section-11 metric, measured with the quantised exported model, not only the full-precision checkpoint. | M |
| NFR-SEC-01 | Release artefacts shall carry SHA-256 checksums generated in CI. | M |
| NFR-SEC-02 | Model files shall be loaded from verified hashes; no remote code execution in model loading (safe formats such as TFLite, ONNX, safetensors). | M |

### 7.6 Openness and licensing

| ID | Requirement | Priority |
| --- | --- | --- |
| NFR-LIC-01 | Source code shall be released under Apache License 2.0. | M |
| NFR-LIC-02 | Model weights shall be released under terms compatible with their training data; v1.0 weights trained on CC BY-NC-SA material shall be labelled non-commercial and share-alike. | M |
| NFR-LIC-03 | A commercially usable model shall be trained only on data whose rights holders permit commercial use (Q2). | M |
| NFR-LIC-04 | Before the first model release, the maintainer shall establish, with the rights holders if needed, whether share-alike and non-commercial terms of training data attach to model weights, and the release policy shall follow the answer. | M |
| NFR-LIC-05 | Every model bundle shall declare its licence and a commercial-use flag in machine-readable metadata, exposed by the library at runtime. | M |

## 8. Data strategy and licensing

v1.0 is trained on existing resources: CFinSL sign tokens are the main FinSL training and test data, Signbank and Suvi add citation forms and vocabulary metadata, and ASL datasets provide pretraining. No new data collection campaign is planned. All existing FinSL material is non-commercial, so v1.0 models are non-commercial (section 7.6).

### 8.1 Inventory of FinSL resources

| Resource | Content | Licence / access | Use in v1.0 |
| --- | --- | --- | --- |
| [Corpus of Finnish Sign Language (CFinSL)](https://www.sign-lang.uni-hamburg.de/lr/compendium/corpus/cfinsl.html), University of Jyväskylä | About 91 h recorded from 104 signers; the published annotated part holds about 15 h from 21 signers with over 107,000 glossed tokens, ID-glosses linked to Signbank and fingerspelling coded ([corpus paper](https://www.sign-lang.uni-hamburg.de/lrec/pub/20004.pdf)) | Elicited narratives public under CC BY-NC-SA 4.0; conversations RES, for academic use with personal access rights and a research plan ([Kielipankki](https://www.kielipankki.fi/corpora/cfinsl/)) | Main source: sign tokens cut by ID-gloss time spans for training and signer-disjoint testing; fingerspelling segments; ground truth for segmentation |
| [Suomen Signbank](https://signbank.csc.fi/) | About 3,000 FinSL and FinSSL signs with citation video, ID-gloss and Finnish and Swedish equivalents ([compendium](https://www.sign-lang.uni-hamburg.de/lr/compendium/lex/finnishsignbank.html)) | CC BY-NC-SA 4.0 | Vocabulary IDs and metadata; citation examples per sign for training or cross-domain testing; alphabet videos |
| [Suvi online dictionary](https://www.sign-lang.uni-hamburg.de/lr/compendium/lex/suvi.html), Finnish Association of the Deaf | About 1,200 signs in the compendium record, with citation videos and example sentences | Licence not stated; permission requested | If permitted: citation examples, example-sentence clips and Finnish equivalents; not used in released models until then |
| FinSL SignWiki, Sign Language Library (viittomakielinenkirjasto.fi) | Community dictionary and open video archive | Per item | Candidate unlabelled video for self-supervised pretraining, if licences allow |
| Earlier FinSL vision research (Aalto, JYU, e.g. SLMotion) | Methods and small annotated sets | Per publication | Literature, baselines |

### 8.2 Transfer-learning sources (other sign languages)

| Dataset | Size | Use |
| --- | --- | --- |
| Google Isolated Sign Language Recognition (Kaggle) / [PopSign ASL v1.0](https://proceedings.neurips.cc/paper_files/paper/2023/hash/00dada608b8db212ea7d9d92b24c68de-Abstract.html) | 175,023 usable clips, 250 signs, 47 Deaf signers, smartphone selfie camera | Pretraining isolated-sign encoder; same landmark format as MediaPipe |
| Google ASL Fingerspelling (Kaggle) | More than 3 million fingerspelled characters as landmarks ([NVIDIA](https://blogs.nvidia.com/blog/2023/10/23/nvidia-life-kaggle-ai-contest-sign-language-recognition)) | Pretraining fingerspelling encoder; ASL and FinSL alphabets share many handshapes |
| [ASL Citizen](https://arxiv.org/abs/2304.05934v2) | 83,399 videos, 2,731 signs, 52 signers | Pretraining; proven transfer to Icelandic SL |
| [WLASL](https://arxiv.org/abs/1910.11006v2) | 2,000+ words, 100+ signers | Benchmark comparability |
| [OpenHands](https://arxiv.org/pdf/2110.05877) pose datasets | 7 datasets, 6 sign languages, plus 1,129 h Indian SL pose for self-supervision | Multilingual pretraining |

The licence of each transfer dataset shall be verified before use; it decides only whether a later commercial model may use it (NFR-LIC-03, Q3).

### 8.3 Building the training set from existing data

The training set is built by importing and cutting existing material, in eight steps, not by recording new signers.

1. **Access.** Download the public CFinSL release and apply for RES access to the conversations with a short research plan; ask the Finnish Association of the Deaf whether Suvi videos may be used for training.
2. **Import.** Convert ELAN annotations to segment lists, cut each ID-glossed token with a short margin, and keep fingerspelling segments with their spelled text (FR-DAT-01).
3. **Landmarks.** Run the landmark backend once over all clips and cache the result (FR-DAT-05).
4. **Audit.** Count tokens and distinct signers per gloss; set aside depicting signs, gestures and pointing, which are not lexical signs (FR-DAT-03).
5. **Vocabulary.** Select the lexical signs that meet the thresholds in section 8.4.
6. **Citation forms.** Add Signbank, and if permitted Suvi, citation videos for the selected signs, either as extra training examples or as the cross-domain test (NFR-ACC-09).
7. **Negatives.** Use corpus tokens of signs outside the vocabulary, and stretches between signs, as out-of-vocabulary and non-sign examples for abstention.
8. **Held letters.** A small set of held letters may be captured with the demo app's capture mode by the maintainer and a few willing signers, as in the reference project (NFR-PRIV-03).

### 8.4 Vocabulary selection

The v1.0 vocabulary is chosen by the data and the usability criteria. Candidates are lexical signs with at least 20 tokens from at least 5 different signers in CFinSL, ranked by token count. v1.0 keeps the largest set of candidates on which the Must criteria in section 7.1 hold for held-out signers, aiming for at least 100 signs. Visually similar signs are kept rather than merged, so that the benchmark measures fine distinctions.

### 8.5 Splits and data governance

- Splits are by signer, never by clip. With about 20 annotated signers, development uses signer-grouped cross-validation, and release numbers come from one frozen held-out group of at least 4 signers.
- Pretraining data contains no FinSL signers; dictionary videos whose signer is known to appear in the corpus go to that signer's split.
- Vocabulary and sign IDs are versioned; a renamed or merged Signbank entry keeps a mapping from old to new ID so that callers do not break.
- The data manifest records the source, version and licence of every clip; nothing enters training without an entry.
- A datasheet describes the derived training set, even though the set itself is not redistributed.

## 9. System architecture overview

The system is a pose-first, on-device pipeline: video is turned into landmarks on the user's device, small sequence models recognise signs from the landmarks, and only structured results reach the caller.

```mermaid
flowchart LR
  subgraph RT["Recognition engine (v1.0 deliverable)"]
    CAP["Capture + landmarks<br/>MediaPipe Holistic, pluggable backend"] --> PRE["Preprocess + segment<br/>normalise, mask gaps, find sign boundaries"]
    PRE --> REC["Recognisers<br/>fingerspelling (CTC), isolated signs; spotting"]
    REC --> DEC["Decoder + filter<br/>lexicon, vocabulary subset, abstain"]
    DEC --> API["Result API<br/>versioned JSON, confidence, alternatives"]
    API --> HOST["Caller<br/>demo app, CLI, later apps and SDKs"]
  end
  subgraph OFF["Offline platform (open, reproducible)"]
    SRC["Data sources<br/>CFinSL, Signbank, Suvi; ASL and other SL sets"] --> IMP["Importers + manifests<br/>ELAN, Signbank, Suvi, audit, landmark cache"]
    IMP --> TRAIN["Training<br/>multilingual pretrain, FinSL fine-tune"]
    TRAIN --> EVAL["Evaluation<br/>signer-independent, per-signer, robustness"]
    EVAL --> REG["Model registry<br/>versioned models, model cards, checksums"]
    REG --> EXP["Model exports<br/>ONNX, TFLite, spec and golden vectors"]
  end
  REG -- ships versioned models --> REC
```

The top row is the engine that v1.0 ships; the bottom row is how its models are produced. Applications, platform SDKs and services that embed the engine are built later on the Python API or the exported models.

### 9.1 Key architectural decisions

| ID | Decision | Rationale | Alternatives considered |
| --- | --- | --- | --- |
| AD-1 | Landmarks (pose) as the model input, not raw RGB | Small models, privacy (no pixels needed after extraction), proven in Kaggle ASL winners and low-resource transfer; MediaPipe gave the best poses in the [Icelandic study](https://arxiv.org/pdf/2609.25862) | RGB video models (I3D, video transformers): heavier, privacy-sensitive; RGB-pose fusion gives modest gains ([Uni-Sign](https://arxiv.org/pdf/2501.15187v2)), kept as a research option |
| AD-2 | On-device inference by default | GDPR data minimisation, offline use, no server cost for integrators | Cloud API only: rejected as default, out of scope for v1.0 |
| AD-3 | Isolated-sign model: 1D temporal convolutions plus transformer encoder over landmark sequences, about 2–8 M parameters | Architecture family that dominated Google's isolated-sign competition under on-device size limits ([2nd place write-up](https://github.com/ffs333/2nd_place_GISLR)); fast on mobile CPUs | ST-GCN / SL-GCN graph models: strong with large data but data-hungry ([Icelandic study](https://arxiv.org/pdf/2609.25862)); evaluated as baselines |
| AD-4 | Fingerspelling model: encoder of the same family with CTC decoding, optional lexicon beam search | Matches speech-style architectures that won the ASL fingerspelling challenge (Squeezeformer, [NVIDIA](https://blogs.nvidia.com/blog/2023/10/23/nvidia-life-kaggle-ai-contest-sign-language-recognition)) | Per-frame classifier as in the reference repo: fails on movement letters and letter transitions |
| AD-5 | Pretrain on ASL and multilingual landmark data, then fine-tune on FinSL with the encoder frozen first | Largest documented gains for low-resource sign languages ([Icelandic study](https://arxiv.org/pdf/2609.25862), [OpenHands](https://arxiv.org/pdf/2110.05877)) | FinSL-only training: insufficient data |
| AD-6 | Training in PyTorch; export to ONNX, TFLite / LiteRT and Core ML | Research ecosystem plus mobile runtimes on all target platforms | TensorFlow end to end as in the reference repo: fewer current research models |
| AD-7 | Vocabulary identities are Suomen Signbank ID-glosses | Aligns with the national annotation standard and corpus work | Own label set: would fragment FinSL resources |

### 9.2 Components

| Component | Responsibility | Technology (proposed) |
| --- | --- | --- |
| Landmark backend | Per-frame pose, hand and face landmarks | MediaPipe Holistic Landmarker; adapter interface |
| Preprocessor | Normalisation, landmark subset, resampling, interpolation, hand dominance | Python reference implementation, specified for re-implementation (FR-OUT-04) |
| Segmenter | Sign start and end detection in live streams | Lightweight temporal model plus heuristics |
| Recognisers | Fingerspelling (CTC), isolated signs, later spotting | PyTorch models exported to ONNX and TFLite, INT8 quantised |
| Decoder and filter | Lexicon beam search, vocabulary subset, calibration (temperature scaling), abstention | Python |
| Library API and CLI | Streaming and batch recognition, result schema | Python package (PyPI) |
| Demo application | Webcam view, landmark overlay, live results | Python with OpenCV, as in the reference project |
| Data tooling | ELAN, Signbank and Suvi importers, data audit, landmark cache, manifests | Python, local encrypted storage |
| Training and evaluation | Pretraining, fine-tuning, metrics, model cards, benchmark harness | PyTorch, Hydra configs, MLflow or equivalent tracking |
| Model registry | Versioned artefacts with model cards and checksums | GitHub Releases or Hugging Face Hub |

### 9.3 Architecture spikes before M1

Three spikes in phase 0 retire the largest unknowns before targets are frozen.

1. **Data audit.** Import CFinSL, count tokens per gloss and per signer, and fix the v1.0 vocabulary and splits (sections 8.3 to 8.5). This gives the candidate signs.
2. **Landmark backend and export.** MediaPipe Holistic versus separate Hand and Pose landmarkers on corpus video and on the laptop webcam (frame rate, hand-detection failures, jitter), plus a prototype recogniser exported to ONNX and TFLite to confirm parity and the size budget.
3. **Transfer-learning curve.** An ASL-pretrained encoder fine-tuned on the 50 most frequent CFinSL signs, with learning curves over examples per sign, to estimate how many signs can meet the section 7.1 criteria.

## 10. Library API and model artefacts

v1.0 is used through a Python package and portable model files; one versioned result schema lets platform SDKs built later return the same results.

### 10.1 Deliverables

| Deliverable | Contents | Runs on |
| --- | --- | --- |
| Python package `finsl` (PyPI) | Streaming and batch recognition API, CLI, demo app | Python 3.10+ on Windows, macOS, Linux; CPU |
| Model bundles | ONNX and TFLite file per recogniser, vocabulary file, model card, checksum, licence | Any ONNX Runtime or LiteRT environment |
| Preprocessing specification | Written specification of landmark normalisation, resampling, segmentation and decoding, with golden test vectors | Reference for future SDK implementations |
| Benchmark harness | Script that measures latency, frame rate and memory of an exported model on a device | Desktop and Android |

Package names are placeholders until the project name is fixed (Q8).

### 10.2 Core API (illustrative, Python)

```python
from finsl import Recognizer

rec = Recognizer(
    tasks=["fingerspelling", "isolated"],
    vocabulary="core",            # or a list of Signbank IDs
    min_confidence=0.6,           # below this: "unknown"
)
for result in rec.stream(camera=0):    # or rec.recognize_video("clip.mp4")
    print(result.task, result.status, result.candidates[:5])
```

### 10.3 Result schema (v1)

```json
{
  "schema": "finsl.result/1",
  "model": { "id": "finsl-isr-core", "version": "1.0.0",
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

Fingerspelling results use the same envelope with `"task": "fingerspelling"`, a `text` field, per-character confidences and `partial: true` for streaming hypotheses. Sign IDs and glosses above are examples only.

### 10.4 Integration guarantees

- Semantic versioning for the package, the schema, vocabularies and models separately.
- The preprocessing specification and golden vectors (FR-OUT-04) are versioned with the models, so a later SDK can prove it matches.
- Landmark fixtures and a mock recogniser (FR-OUT-05) make integrations testable without cameras or GPUs.
- English documentation: quick start, API reference, model cards and a troubleshooting guide for capture problems.
- Time to first result for a new developer following the quick start: under 30 minutes.

## 11. Success metrics and evaluation protocol

v1.0 succeeds when it meets the section 7.1 release criteria on a frozen signer-independent benchmark and others can reproduce and build on the results.

### 11.1 Model metrics

| Metric | Definition | Applies to |
| --- | --- | --- |
| Top-1 / top-5 accuracy | Share of test clips whose true sign is first / within the first five | Isolated signs |
| Macro-averaged accuracy | Mean per-sign accuracy, so rare signs count equally | Isolated signs |
| CER | Character edit distance divided by reference length | Fingerspelling |
| Normalised Levenshtein score | 1 − CER, the metric used in Google's ASL fingerspelling challenge, for comparability | Fingerspelling |
| Boundary F1 | Precision and recall of detected sign start and end within ±200 ms of annotation | Segmentation |
| Selective accuracy and coverage | Accuracy on accepted predictions and share accepted at a threshold | Abstention |
| ECE | Expected calibration error over 15 bins | All |
| OOV AUROC | Separation of in-vocabulary from out-of-vocabulary signs by confidence | Isolated signs |
| Per-signer spread | Lowest and highest per-signer top-1 or CER, with confidence intervals | All |
| Latency p50 / p95, fps, model size | Measured on the reference laptop with the quantised model | All |

### 11.2 Evaluation protocol

1. Splits are signer-disjoint (section 8.5): signer-grouped cross-validation during development and one frozen held-out group, evaluated only for releases.
2. Every reported number carries a 95% bootstrap confidence interval over signers; release numbers come from 3 training seeds.
3. Results are reported on corpus tokens, on dictionary citation videos (NFR-ACC-09) and under synthetic perturbations (NFR-ROB-01). Before release, two or three fluent signers try the closed-vocabulary mode in the demo app, to check that the NFR-ACC-03 level is usable in practice.
4. Baselines are always reported: a reference-repo-style per-frame classifier (held letters), a published pose transformer (SPOTER), and the project model with and without ASL pretraining, so that the contribution of transfer learning is visible.
5. Ablations cover landmark subsets (with and without face) and learning curves over examples per sign.
6. The split definition and evaluation script are published (FR-EVA-03), so that anyone with the same corpus access can reproduce the numbers.
7. Evaluation code, configs and checkpoints for every published number are tagged and archived (FR-EVA-04).

### 11.3 Project outcome metrics

| Metric | Target |
| --- | --- |
| Release numbers regenerated from tagged code and manifests | All |
| Independent reproduction of v1.0 results | Reported |
| Projects or prototypes built on the library | Reported |

## 12. Release plan

Work proceeds in four gated phases to v1.0, followed by later phases. A phase ends when its exit criteria are met; this document sets no dates.

| Phase | Deliverables | Gate |
| --- | --- | --- |
| M0 Foundation (phase 0) | Repo, CFinSL access, Suvi permission request; importers, landmark cache, licence checks; data audit and two technical spikes | Vocabulary and splits fixed, documented in the wiki |
| M1 Fingerspelling (phase 1) | CFinSL fingerspelling segments, ASL pretraining; fingerspelling model, demo app preview; signer-disjoint benchmark splits | Word in top 3 ≥ 90% with lexicon, dev signers |
| M2 Isolated signs (phase 2) | Isolated-sign model on CFinSL tokens; citation-video test from Signbank and Suvi; ONNX and TFLite exports, parity tests | Top 5 ≥ 90% on dev signers for 30+ signs; export parity passes |
| **M3 Version 1.0 (phase 3)** | Largest vocabulary meeting the criteria, and fingerspelling; Python package, frozen benchmark; model cards, spec, demo app | Usability criteria met; results reproducible from tags |
| v2.0 Scale (phase 4) | Larger vocabulary as data allows; sign spotting in continuous signing; platform SDKs (Web, Android, iOS) | Spotting targets set at the v1.0 review |
| v3.0 Continuous (research track) | Continuous recognition to glosses; self-supervised FinSL pretraining; groundwork for translation | Research go / no-go on FinSL data volume |

Each phase ends at a gate (right column). The maintainer checks the criteria and records the result in the wiki before the next phase starts; a phase that misses its gate is extended, not skipped.

## 13. Risks and mitigations

The largest risks are data access, too few examples per sign, and the non-commercial terms of all existing FinSL data; transfer learning and a vocabulary chosen by the data address the first two.

| ID | Risk | Likelihood | Impact | Mitigation | Trigger to act |
| --- | --- | --- | --- | --- | --- |
| R1 | All existing FinSL data is non-commercial (CC BY-NC-SA, RES, or unstated for Suvi), so v1.0 models cannot be used commercially | High | High | Release v1.0 as non-commercial (NFR-LIC-02); ask the University of Jyväskylä and the Finnish Association of the Deaf about commercial terms; train a commercial model only when permitted (NFR-LIC-03) | Before the first model release |
| R2 | RES access to the CFinSL conversations, or permission for Suvi, is refused or slow | Medium | High | Start with the public CFinSL narratives and Signbank; no step depends on a single source | No answer at the M0 gate |
| R3 | Transfer from ASL is weaker than expected because FinSL handshapes, locations and mouthings differ | Medium | High | Multilingual pretraining, face landmarks, self-supervised pretraining on unlabelled FinSL video | Fine-tuned model < 10 points above the FinSL-only baseline |
| R4 | Too few signs have enough corpus tokens for a 100-sign vocabulary | Medium | High | Citation videos as extra examples, lower thresholds, few-shot enrolment (FR-ISR-07), a smaller v1.0 vocabulary if the audit demands it | Data audit finds < 100 qualifying signs |
| R5 | Models trained on corpus recordings (fixed cameras, even lighting) degrade on home webcams | High | Medium | Augmentation (rotation, scale, speed, landmark noise), dictionary-video test, robustness reporting, capture guidance (FR-CAP-04) | Demo-app checks clearly worse than test results |
| R6 | Models are used beyond their intended use, for example as an interpreter replacement | Medium | Medium | Intended and out-of-scope uses stated in every model card (NFR-PRIV-05); abstention by default | Reports of such use |
| R7 | About 20 signers make per-signer variance high and results unstable | High | Medium | Signer-grouped cross-validation, bootstrap intervals over signers, reporting the spread rather than one number | Confidence intervals wider than 10 points |
| R8 | Upstream dependency change (MediaPipe API or licence) | Low | Medium | Backend adapter (FR-CAP-06), pinned versions | Deprecation notice |
| R9 | Corpus data is mishandled: copied, shared or kept after access ends | Low | High | Private encrypted storage, a manifest entry for every clip, deletion when access ends (NFR-PRIV-02) | Any incident |
| R10 | Single maintainer: limited time and no backup | High | High | Narrow scope, automation, documentation good enough for others to continue, phases that each leave a usable result | Any phase stalls |
| R11 | Accuracy targets are not reachable with the available data | Medium | High | Learning-curve spike in phase 0, criteria stay fixed and the vocabulary shrinks instead | Fewer than 30 signs meet NFR-ACC-01 on development signers at the M2 gate |
| R12 | Automatic segmentation is unreliable in live use | High | Medium | Push-to-sign input (FR-ISR-05), boundary metric (NFR-ACC-10) | Boundary F1 < 0.70 |
| R13 | Signbank IDs change as the lexicon evolves | Medium | Low | Versioned vocabulary with ID mapping (section 8.5) | Signbank release with renamed entries |
| R14 | Landmark backend updates shift landmark statistics and silently degrade accuracy | Medium | Medium | Backend version pinned per model bundle (FR-CAP-07), re-extraction and re-evaluation before upgrades | New backend release |
| R15 | Corpus tokens are short and co-articulated, while live users often sign citation forms | High | Medium | Citation videos in training and as a separate test (NFR-ACC-09) | Citation-video top 5 more than 10 points below corpus top 5 |

## 14. Open questions and assumptions

Where scope was unclear, this draft makes a recommendation and records it here for a decision.

### Open questions

| ID | Question | Recommendation in this draft | Decide by |
| --- | --- | --- | --- |
| Q1 | Which recognition tiers belong in v1.0? | Fingerspelling plus isolated signs at the section 7.1 criteria; spotting in v2.0; continuous as research | M0 gate |
| Q2 | Will the University of Jyväskylä and the Finnish Association of the Deaf allow commercial use of models trained on CFinSL, Signbank or Suvi? | Ask in phase 0; plan v1.0 as non-commercial either way | Before a commercial model |
| Q3 | Which licences apply to the Kaggle ASL datasets, PopSign, ASL Citizen and OpenHands data? | Verify each; non-commercial terms are acceptable for v1.0 | M0 gate |
| Q4 | Does CFinSL RES access cover training and releasing models, not only linguistic research? | Ask the Language Bank of Finland when applying | M0 gate |
| Q5 | Which laptop defines the performance targets? | The maintainer's own laptop, named in the wiki | M0 gate |
| Q6 | Is Finland-Swedish Sign Language in scope at any point? | Not in v1.0; the FinSSL part of CFinSL could support it later | v1.0 review |
| Q7 | Is there a budget for GPU compute? | One consumer GPU or rented cloud GPUs for pretraining; fine-tuning fits on 24 GB (FR-TRN-01) | M0 gate |
| Q8 | Project and package name | A neutral name without trademarks | M0 gate |
| Q9 | Should face landmarks be included by default? | Yes for the model input (lips, brows, eyes only) | M1 gate |
| Q10 | Is a v1.0 with fewer than 100 signs worth releasing if that is the largest set meeting the criteria? | Yes, if it is at least 30 signs, enough for closed-vocabulary use (NFR-ACC-03) | M2 gate |
| Q11 | Do share-alike or non-commercial terms of training data attach to model weights? | Treat as yes until the rights holders say otherwise (NFR-LIC-04) | Before the first model release |
| Q12 | When do the repository and wiki become public? | When the licence and data-handling notes are in place, at the latest at the M1 gate | M0 gate |

### Assumptions

- An ordinary front-facing RGB camera at 720p and 25–30 fps is available.
- Users sign facing the camera, upper body visible, one signer in frame.
- MediaPipe Holistic stays available under Apache 2.0.
- Cross-lingual transfer from ASL and other sign languages improves FinSL accuracy, as reported for Icelandic Sign Language.
- The public CFinSL release and Suomen Signbank stay available under their current licences.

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
19. Salonen, Wainio, Kronqvist & Keränen (2019). *Annotation convention of the Corpus of Finland's Sign Languages*, University of Jyväskylä (cited in the [CFinSL compendium entry](https://www.sign-lang.uni-hamburg.de/lr/compendium/corpus/cfinsl.html)).

### Law, standards and policy

20. *Sign Language Act 359/2015* (Finland). [finlex.fi](https://www.finlex.fi/en/legislation/translations/2015/eng/359)
21. EU AI Act, *Annex III: High-risk AI systems.* [AI Act Service Desk](https://ai-act-service-desk.ec.europa.eu/en/ai-act/annex-3); Regulation (EU) 2024/1689, art. 4 (AI literacy) and art. 50 (transparency).
22. Regulation (EU) 2016/679, General Data Protection Regulation (arts. 6, 9, 35).
23. Act on the Provision of Digital Services 306/2019 (Finland); Directive (EU) 2016/2102 on web accessibility; EN 301 549; W3C WCAG 2.2.
24. Finnish National Board on Research Integrity (TENK), *Ethical principles of research with human participants and ethical review in the human sciences in Finland.*
25. ISO/IEC/IEEE 29148:2018, *Systems and software engineering — Life cycle processes — Requirements engineering.*
26. Gebru et al., *Datasheets for Datasets*; Mitchell et al., *Model Cards for Model Reporting* (documentation practices adopted in FR-EVA-02 and section 8.5).

## 16. Review record

This version results from twelve review rounds, each by a reviewer taking one position, followed by a revision. Rounds 1 to 7 produced version 0.2; rounds 8 to 12 rescoped it to version 0.3. The table lists the main findings and where each was resolved.

| Round | Reviewer position | Key findings | Resolution |
| --- | --- | --- | --- |
| 1 | Adversarial solution architect | Accuracy targets lacked evidence; latency undefined around segmentation; fairness gaps untestable with 30 test signers; share-alike status of weights unclear; preprocessing parity across four platforms unaddressed; no resourcing; test-signer leakage through pretraining possible | Release minimums vs targets with literature rationale (7.1); latency budget and segmentation delay (7.2); 40 test signers and CI-based fairness gate (7.5); NFR-LIC-04/05; NFR-REL-04 and spikes (9.3); resourcing assumption (12); leakage and vocabulary-versioning rules (8.5); R11–R13 |
| 2 | Deaf native FinSL user | Deficit framing and interpreter-replacement fears; no guaranteed fallback; results should lead with sign video; landmarks are still identifying; contributors need pay, credit and a veto; deafblind users not addressed | Guiding principles and extended non-goals (2); FR-SAFE-01 to 04 (6.9); NFR-PRIV-02 strengthened; NFR-A11Y-02 raised to Must, A11Y-05 added; compensation and governance rows (8.3) |
| 3 | Learner and hearing parent | Free classification is weak feedback for practice; parameter feedback risks misleading learners; learners' signing differs from training data | Practice mode FR-ISR-08; validated parameter feedback FR-ISR-09 (v2.0); learner subgroup in NFR-FAIR-01; learner stories (4) |
| 4 | App developer | No way to test without camera; model licence invisible at runtime; app size; device lifecycle; cross-platform frameworks | FR-OUT-05 to 08; licence and vocabulary in result schema (10.3); NFR-PERF-04b; documentation and LTS guarantees (10.5) |
| 5 | Public-service accessibility lead | Procurement needs compliance artefacts; AI Act transparency and AI literacy; ethics review of data collection; regulated-use boundary | NFR-PRIV-08 to 10; medical-use non-goal; R14 |
| 6 | Researcher and community partners (JYU, Finnish Association of the Deaf) | Hidden test set needs a public dev split; baselines should include published models; persistent identifiers; corpus annotators would benefit from draft annotation; annotation convention not cited | FR-DAT-04/05, FR-EVA-03; protocol (11.2) with SPOTER and SL-GCN baselines and learning curves; adoption metrics include advisory-board approval (11.3); Salonen et al. (2019) cited |
| 7 | Technical adversary (ML, data, engineering) | Landmark-backend drift; variable camera frame rates; fingerspelling transitions lost at low fps; no negative examples for abstention; calibration only in the studio; quantisation regressions; co-articulation gap; membership inference on weights | FR-CAP-07, FR-PRE-04, FR-FS-06; negative examples (8.3); in-the-wild calibration (NFR-ACC-05); on-device quantised regression gate (NFR-MNT-02); context stress test (11.2); R15–R17 |
| 8 | Scope review against the reference ASL project | Text and interpreter fallbacks, deployer packs, accessibility studies, a service, platform SDKs and adoption metrics are application concerns beyond the reference project's layer | Fallback, accessibility, service and SDK requirements removed; scope comparison (5.1); integration as a non-goal (2) |
| 9 | Solo maintainer | The plan assumed an advisory board, partners, paid contributors and a team, and carried a dated timeline | Stakeholders and risks sized for one maintainer (3, R10); release plan as gated phases without dates (12) |
| 10 | Data realism | Recording 30+ volunteer signers and 12,000 clips is not realistic for one person, while CFinSL, Signbank and Suvi already hold many signers | Data plan rebuilt on existing corpora (8); vocabulary set by a data audit (8.4); v1.0 models non-commercial (7.6); consent, DPIA and recording-tool requirements removed |
| 11 | Technical review of the rescoped plan | 300 signs at 65% top-1 is not supported by about 20 annotated signers; subgroup fairness bounds cannot be tested; phone targets need a test phone; SBOM, signing and membership-inference checks are oversized | At least 100 signs with lower minimums (7.1); per-signer reporting and grouped cross-validation (7.4, 11.2); phone numbers reported only (7.2); checksums only (7.5) |
| 12 | Product owner | Accuracy minimums were fitted to the expected data, not to what makes the system usable; 50% top-1 is not a usable system | Criteria derived per use case with stated reasons and sources (7.1); vocabulary size gives way instead of accuracy (8.4, Q10) |

Findings that need a decision rather than a revision are recorded as open questions in section 14, mainly Q2, Q4 and Q10.
