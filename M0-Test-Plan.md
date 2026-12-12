# M0 Test Plan: Foundation gate

Version 1.1 · 2026-12-12 · Gate: M0 Foundation (PRD v0.5, section 12) · Strategy: [QA Strategy](QA-Strategy)

## 1. Scope

The M0 gate decides whether the plan proceeds to model training. It passes when the four checks that decide it pass (section 3) and at least 30 candidate signs exist (PRD 8.4). Of the six phase 0 checks (PRD 9.3), the transfer-learning check decides the M1 gate and the test-signer check decides the M2 gate; at M0 both are run where their inputs exist and reported, without deciding the gate.

**Items under test**

| Item | Requirements |
| --- | --- |
| CFinSL importer | FR-DAT-01, FR-DAT-04, PRD 8.6 |
| Signbank importer (Suvi and S-pot when permitted) | FR-DAT-02, FR-DAT-04 |
| Landmark cache | FR-DAT-05, FR-CAP-05 |
| Data audit | FR-DAT-03, PRD 8.4 |
| Phase 0 checks | PRD 9.3, 7.2, NFR-PERF-01, NFR-PERF-02 |
| M0 gate command | PRD 12 |
| Data access, privacy and licence conditions | PRD 8.3, NFR-PRIV-02, NFR-PRIV-03, NFR-PRIV-04, NFR-LIC-03, G7 |

**Not tested at M0:** recognition models, the library API, the demo application, exports. They are deliverables of M1 to M3.

## 2. Interfaces under test

The tests drive the `finsl` command-line tool and read its JSON outputs. Contracts are JSON Schema 2020-12 files in `tests/acceptance/contracts/`; command names and flags are defined in one adapter, `tests/acceptance/finsl_cli.py`.

| Command | Output | Contract |
| --- | --- | --- |
| `finsl import cfinsl --eaf DIR --video DIR --out ROOT` | `ROOT/manifest.jsonl`, `ROOT/folds.json`, `ROOT/import_report.json` | `finsl.manifest/1` per row |
| `finsl import signbank --source PATH --out ROOT` | Rows merged into `ROOT/manifest.jsonl` | `finsl.manifest/1` |
| `finsl landmarks extract --manifest M --cache DIR` | Cache files; JSON summary on stdout | `finsl.extract/1` |
| `finsl audit --manifest M --cache DIR --out FILE [--min-tokens N --min-signers N]` | Audit report | `finsl.audit/1` |
| `finsl check NAME --out FILE [inputs]` | Check report | `finsl.check/1` |
| `finsl gate m0 --reports DIR --out FILE` | Gate report | `finsl.gate/1` |

Exit codes: 0 pass, 1 check failed, 2 usage error, 3 required input missing (status `blocked`). The gate takes the worst status of its deciding checks, with `fail` worse than `blocked`; a missing report of a deciding check counts as not passed. The gate report lists the status of all six checks.

## 3. Phase 0 checks: criteria and evidence

| Check | Decides | Measured | Pass criterion | Decision on failure (PRD 9.3) | Input | Run by |
| --- | --- | --- | --- | --- | --- | --- |
| `data-audit` | M0 | Lexical signs with ≥ 20 tokens from ≥ 5 signers in the imported corpus data, ranked by tokens; frame rate, resolution, camera views | ≥ 30 candidate signs | Add S-pot and Suvi data if permitted; still < 30: stop and revise the plan | Audit report | Maintainer, data machine |
| `landmark-quality` | M0 | Share of frames of lexical tokens in which every hand the annotation marks as active is detected; overall and per signer | ≥ 0.80 (inclusive) | Test hand tracking on cropped video; if that fails, corpus tokens cannot be used and the plan is revised | Audit report with landmark measurements | Maintainer, data machine |
| `hardware-benchmark` | M0 | Sustained frame rate and 95th percentile per-frame latency of the landmark backend at 1280 × 720, with the machine specification | Machine within the reference class, and ≥ 20 frames per second sustained | Lighter backend configuration, or raise the minimum hardware | A recording of a person signing at 720p 30 fps, ≥ 10 s | Maintainer, reference machine |
| `landmark-compat` | M0 | Points shared between Holistic Landmarker output (33 body, 478 face, 21 per hand) and the Kaggle isolated-sign files (33 body, 468 face, 21 per hand) | Both hands fully shared; landmark subset of FR-PRE-03 written to a versioned mapping | None in PRD 9.3: a source without both hands cannot be used for pretraining | One pretraining landmark file | Maintainer |
| `transfer` | M1 | Cross-validated top-5 accuracy against vocabulary size and tokens per sign, with and without pretraining | Estimated N ≥ 30, consistent with the M1 gate | Revise the section 8.4 thresholds; estimate N | Cross-validation results | Maintainer, data machine |
| `test-signers` | M2 | Fluent signers who consent in writing and appear in no training data | ≥ 3 qualifying signers | The release waits | Roster with pseudonymous IDs | Maintainer |

Interpretations fixed by this plan:

- **Candidate signs** count corpus tokens only. Dictionary citation clips add training data but do not count as tokens or signers, because one clip per sign says nothing about signer variation.
- **Uncertain annotations** (gloss `ZZZ`, or child codes `@epä`, `@hv`, `@kes`) are never lexical. Gloss categories follow the CFinSL annotation guidelines: `OS:` and `OS(B):` pointing, `_kv…` depicting, `_sa` fingerspelling, `_ele` gesture, `_num` numeral.
- **Two-handed tokens**: one sign annotated on the right-hand and left-hand tiers with the same gloss and overlapping times is one segment with `hands: both`, spanning both annotations.
- **The hardware benchmark** runs on video of a person signing. MediaPipe Holistic runs its hand and face stages only when a person is found, so video without a person underestimates the cost. The backend alone uses part of the 50 ms frame budget of NFR-PERF-02; the report states the remaining headroom for recognition.
- **Folds**: all segments of a signer are in one of folds 0 to 4, assigned deterministically and balanced by token count; dictionary clips have no fold.

## 4. Acceptance scenarios

The scenarios are in `tests/acceptance/features/`.

| Feature | Tier | Scenarios | Requirements |
| --- | --- | --- | --- |
| 01 Import CFinSL annotations | contract | 24 (incl. 13 gloss codes, 3 uncertainty codes) | FR-DAT-01, FR-DAT-04, PRD 8.6 |
| 02 Import Signbank entries | contract | 3 | FR-DAT-02, FR-DAT-04 |
| 03 Landmark cache | contract, needs MediaPipe | 3 | FR-DAT-05, FR-CAP-05 |
| 04 Data audit | contract | 6 | FR-DAT-03, PRD 8.4 |
| 05 Phase 0 checks | contract | 15 | PRD 9.3, 7.2, NFR-PERF-01, NFR-PERF-02, NFR-PRIV-04 |
| 06 M0 gate | contract | 15 | PRD 12 |
| 07 Gate evidence on real data | gate | 7 | PRD 12, 9.3, 8.3, 8.6, NFR-PRIV-02, NFR-PRIV-03, NFR-LIC-03, G7 |

Each contract-tier threshold is tested at its boundary (30 against 29 candidate signs, 0.80 against 0.79 landmark share, 20 tokens and 5 signers against one less). Contract-tier scenarios cannot pass the gate; they show that the tools apply the PRD rules. The gate tier shows that the real data meets them.

## 5. Test data

- **Synthetic**: ELAN files with tiers `ID_<n>_oik` and `ID_<n>_vas` per signer, child tiers `@_<n>_oik` and `@_<n>_vas`, one video per signer plus an overview video per session; a Signbank export (`glosses.csv` and citation videos); a landmark file in the Kaggle isolated-sign layout; manifests with set token and signer counts.
- **Real**: the public CFinSL narratives (parts 1 and 2), Suomen Signbank, and Suvi and S-pot if permitted, in a private data root.

## 6. Manual prerequisites and evidence

These steps need the maintainer's own accounts, agreements or hardware. Each leaves a JSON file in `ROOT/evidence/` that the gate tier reads.

| Step | Evidence | Format |
| --- | --- | --- |
| Publish the privacy notice for the processing of corpus video, before corpus data is imported | `privacy_notice.json` | `{"url": "https://…", "published_at": "YYYY-MM-DD"}` |
| Download the CFinSL narratives from Kielipankki (login, licence acceptance) and the Signbank data | `access.json` | `{"cfinsl_narratives_downloaded": "YYYY-MM-DD", "signbank_downloaded": "YYYY-MM-DD", "suvi_spot_request_sent": "YYYY-MM-DD", "suvi_permission": false, "spot_permission": false}` |
| Ask the Finnish Association of the Deaf for Suvi and S-pot | `access.json`, as above | Permission fields become `true` only with written permission |
| Run the hardware benchmark on a reference-class machine with a recording of a person signing | `reports/hardware-benchmark.json` | Written by `finsl check hardware-benchmark` |
| Find at least 3 fluent test signers with written agreement | `test_signers.json` | `{"signers": [{"id": "T1", "fluent": true, "consent": true, "in_training": false}]}`; agreements stay offline |
| Download one Kaggle isolated-sign landmark file after accepting its terms | File path passed to `landmark-compat` | Parquet |

## 7. Entry and exit criteria

**Entry**: the importers, cache, audit, checks and gate command exist; the contract tier passes in CI.

**Exit (gate passed)**: the gate report has status `pass` with ≥ 30 candidate signs; the gate tier passes against the data root; every check report records the manifest hash it used and that hash equals the current manifest.

**Suspension**: a failed check suspends the gate until its PRD 9.3 decision has been carried out and the check re-run. A blocked check suspends the gate until its input exists.

## 8. Running the tests

```bash
pip install -r tests/acceptance/requirements.txt
pip install .                                     # the finsl package
pytest tests/acceptance --require-impl            # contract tier
pytest tests/acceptance -m gate --gate-root ROOT  # gate tier, on the data machine
pytest tests/acceptance --collect-only -m "contract or gate" --trace-matrix trace.json
```

Gate run on the data machine:

```bash
finsl import cfinsl --eaf CFINSL/eaf --video CFINSL/video --out ROOT
finsl import signbank --source SIGNBANK --out ROOT
finsl landmarks extract --manifest ROOT/manifest.jsonl --cache ROOT/cache
finsl audit --manifest ROOT/manifest.jsonl --cache ROOT/cache --out ROOT/reports/audit.json
finsl check data-audit --audit ROOT/reports/audit.json --out ROOT/reports/data-audit.json
finsl check landmark-quality --audit ROOT/reports/audit.json --out ROOT/reports/landmark-quality.json
finsl check landmark-compat --reference KAGGLE.parquet --out ROOT/reports/landmark-compat.json
finsl check transfer --results CV_RESULTS.json --out ROOT/reports/transfer.json
finsl check test-signers --roster ROOT/evidence/test_signers.json --out ROOT/reports/test-signers.json
# on the reference machine, then copy the report into ROOT/reports/
finsl check hardware-benchmark --video SIGNING_720P.mp4 --frames 300 --out hardware-benchmark.json
finsl gate m0 --reports ROOT/reports --out ROOT/reports/gate.json
pytest tests/acceptance -m gate --gate-root ROOT
```

## 9. Open issues

1. **The hardware benchmark needs a reference-class machine.** A newer or faster machine cannot pass it (PRD 7.2). A suitable machine has to be found or borrowed.
2. **The landmark-quality definition is not in the PRD.** This plan uses the share of lexical-token frames in which every active hand is detected. The PRD should state it.
3. **PRD 9.3 and 12 still list all six checks for M0.** They need the gate assignment of section 1: transfer check at M1, test-signer check at M2.

## 10. Risks to testing

| Risk | Effect | Mitigation |
| --- | --- | --- |
| The released CFinSL files use tier names or gloss codes other than those in the annotation guidelines | Importer misclassifies tokens; synthetic tests pass while real import is wrong | The import report counts tokens per category and lists unrecognised tier names and gloss codes; a fluent signer reviews a sample of classified tokens before the vocabulary is fixed |
| Synthetic video has no person | Cache and benchmark tests do not exercise detection | Detection is measured only on real data (gate tier); benchmark requires a recording of a person |
| MediaPipe version changes between runs | Cached landmarks differ from new ones | Cache key includes backend version (FR-CAP-05); reports record it |
| Corpus data leaks into the repository or CI | Breach of licence and data protection | Gate scenario checks the data root is untracked; CI has no corpus access |
