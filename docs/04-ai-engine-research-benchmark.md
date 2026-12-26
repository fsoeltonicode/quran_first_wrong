# 04 — AI Engine Research & Benchmark Specification

- Document ID: QF-AI-001
- Status: **RESEARCH BASELINE — claims require re-verification**
- Version: 0.1.0
- Authority: Subordinate to [01 — Master Development Plan](01-master-development-plan.md)

## 1. Purpose

Define how Quran First evaluates Quran-recitation AI candidates for on-device memorization assessment. The objective is not to find the most impressive published number, but to establish which engine best detects and localizes real learner errors under the product's offline constraint.

## 2. Selection priorities

1. Correct memorized words and word order.
2. High precision (avoid falsely accusing correct recitation).
3. High recall across supported error types.
4. Reliable word/ayah localization.
5. Stable uncertainty behavior.
6. True on-device operation and acceptable resource use.
7. License compatibility for distribution and commercial use.
8. Tajweed coverage only after a separately defined, validated scope.

A model can be large; size is not an exclusion by itself. It must fit the approved device envelope.

## 3. Candidate landscape

### 3.1 Tilawa v6 — leading POC candidate

Research notes recorded:
- Project: https://tilawa.dev/
- Repository: https://github.com/yazinsai/tilawa
- Model card: https://github.com/yazinsai/tilawa/blob/main/docs/model-card.md
- Release noted: https://github.com/yazinsai/tilawa/releases/tag/v3.0.0
- Android artifact noted: `dev.tilawa:tilawa-android:3.0.0`; verify current artifact/version before use.
- Reported package total about 41.7 MB, composed of streaming model, acoustic verifier, and packed reference assets.
- Reported continuous clean-recitation tests and planted-error tests; model-card metrics include 83.5% planted mistakes caught on simulated phone audio at a stated warning point and 90.0% on studio audio.
- The same notes report only 5 of 54 recorded errors detected in one real-learner sample. That makes it critical not to confuse precision among declared detections with recall across all learner mistakes.
- A larger teacher/research model was described as 580M parameters and research-only/non-streaming.

**Interpretation:** promising mobile POC candidate, not proven best engine and not accepted as production-ready. Re-check release, model-card, SDK API, device support, license and exact evaluation denominators before citing or shipping.

### 3.2 Golden Quran Tasmee Engine — challenger

Research notes recorded:
- Repository: https://github.com/Golden-Quran/tasmee-engine
- Described as native C engine with Android/Kotlin, iOS/Swift, and Flutter integration paths.
- Described streaming Zipformer2 CTC and approximately 25 MB INT8 model.
- Engine code noted as Unlicense; weights noted as CC BY-SA 4.0. Review exact license files, attribution, share-alike scope, and distribution implications before bundling weights.
- Project documentation describes memorization error localization and selected tajweed/phonetic cases.
- A reported 87% exact localization figure for a particular planted similar-verse replacement test and a reported 0.6% incorrect marking on correct-word data are task-specific project claims, not universal real-world accuracy.

**Interpretation:** useful independent challenger to benchmark on the same labeled corpus. Do not infer broad tajweed coverage or real-world recall from selected test cases.

### 3.3 Quran Muaalem / QPS — research/reference candidate

Research notes recorded:
- Model: https://huggingface.co/obadx/muaalem-model-v3_2
- Paper: https://arxiv.org/html/2509.00094v2
- Paper title: “Automatic Pronunciation Error Detection and Correction of the Holy Quran’s Learners Using Deep Learning”.
- Notes describe approximately 848 hours of audio and 286K annotated utterances, with qdat_bench containing 159 real-learner-error samples.
- Quran Phonetic Script (QPS) encodes Quran-specific phonetic/tajweed phenomena.
- Reported benchmark figures include 1.94% average Phoneme Error Rate on qdat_bench and Tajweed F1 75.82% / accuracy 84.7% in the reported protocol.
- Model described as about 660M parameters; mobile streaming deployment is not established by these notes.
- Model licensing and every dataset/asset license must be checked independently.

**Interpretation:** useful research reference or teacher model; not the assumed first mobile runtime.

### 3.4 Streaming and compression research

Research notes recorded:
- Paper: https://aclanthology.org/2026.arabicnlp-main.30.pdf
- Code: https://github.com/Abdullah-Haytham/Streaming-and-Compression-Paper
- Describes compressing a large speech model to an approximately 24.5M parameter INT8 model.
- Reported figures include a 2.1% PER under the paper's protocol and approximately 0.225 real-time factor on a reported mid-range Android CPU.

**Interpretation:** a future research path, not a plug-and-play production engine. Reproduce the protocol, verify Quran-specific data coverage and licenses.

### 3.5 Excluded cloud service class

Qurani.ai/Nabr documentation includes hosted API workflows. The “offline” term in an API context may refer to batch analysis of a recorded file rather than on-device inference. Such a service is excluded from Quran First runtime because the current product decision forbids cloud inference and audio upload.

## 4. Evidence discipline

Every numeric claim must include:
- original source URL and source version/date;
- evaluation dataset and sample count;
- whether data is clean, synthetic/planted, or naturally occurring learner data;
- unit of analysis (word, phoneme, ayah, session);
- metric definition and threshold;
- false-positive/false-negative treatment;
- device and runtime setup;
- whether result was independently reproduced.

Do not compare figures from different tasks as if they were on the same benchmark. In particular:
- PER is not word-error recall.
- Precision among declared detections is not recall of all learner errors.
- Tajweed attribute accuracy is not overall Quran recitation correctness.
- A planted-error test is not a substitute for naturally occurring learner data.
- A model-card claim is not an independent benchmark.

## 5. Benchmark data plan

### Dataset stages

| Stage | Size target | Purpose | Status |
|---|---:|---|---|
| POC smoke set | 300 recordings | Integration and obvious failure detection | **PROPOSED** |
| Internal benchmark | 1,500 recordings | Candidate comparison and error analysis | **PROPOSED** |
| Pre-production validation | 5,000+ recordings | Robustness and release confidence | **PROPOSED** |

These are planning targets, not existing datasets. Sampling must be stratified; repeated clips from one reciter must not leak across train/calibration/test partitions.

### Suggested initial category mix

- 40% correct recitation.
- 15% substitution.
- 15% omission.
- 10% insertion.
- 10% sequence/verse-order deviation.
- 10% interrupted/repeated recitation.

In addition to the recitation-error mix above, create a separately reported **off-target challenge set** containing unrelated ordinary speech, songs/music, silence/non-speech, and Quran passages other than the assigned target. These examples test whether the system verifies the assigned content rather than treating any detected voice or plausible Quran speech as a match. The challenge set is not to be blended into the primary learner-error prevalence estimate.

This distribution is **PROPOSED** and should be revised based on natural error prevalence and product usage. Include adult voices for the first-release audience, multiple voice characteristics, beginner/advanced learners, different microphones, room acoustics, speaking rates, and noise conditions. Obtain consent and use Quran-competent annotators.

Real learner audio is essential. Synthetic/planted examples can supplement, but not replace, natural learner recordings.

## 6. Ground truth and annotation

Each example should identify:
- reciter/session identifier pseudonym;
- reference version and exact passage;
- recited audio span;
- expected token sequence;
- actual recited sequence where annotatable;
- error type and word/ayah location;
- audio quality labels;
- recitation interruption/restart behavior;
- annotator confidence and adjudication status.

Use at least two qualified annotators for difficult or disputed examples and an adjudication process. Preserve uncertainty in ground truth; do not force disputed cases into clean labels.

Dataset partitioning must be reciter-independent and, where possible, passage-independent for generalization analysis. Keep a frozen test set unavailable during threshold tuning.

## 7. Metrics and reporting

Minimum reporting:

| Metric | Definition / requirement |
|---|---|
| Word Error Rate (WER) | Sequence edit distance / reference word count; state tokenization policy |
| Error precision | TP / (TP + FP) for declared errors |
| Error recall | TP / (TP + FN) for actual errors |
| False-positive rate | Report at event, word, and session levels where possible |
| Localization accuracy | Exact word match and tolerance windows; both reported |
| Error-class recall | Per omission, substitution, insertion, repetition, sequence |
| Target-passage identification | Correct identification of the assigned surah/ayah/passage before scoring recitation correctness |
| Off-target false-acceptance rate | Share of unrelated speech/music, silence/non-speech, or wrong-passage examples incorrectly accepted as the assigned task |
| Task-qualification precision | Share of emitted task-qualified decisions that satisfy adjudicated target-identity, coverage, and sequence ground truth |
| Uncertain rate | Share of sessions/segments emitted as uncertain |
| Coverage vs risk | Accuracy/precision/recall as thresholds vary |
| Latency / RTF | Streaming latency and real-time factor |
| Resource use | Peak RAM, CPU, battery, thermal behavior |
| Offline compliance | Network capture and airplane-mode evidence |

Report confusion matrices, per-reciter and per-device slices, confidence intervals, and failure examples. Never report only a pooled score.

### Provisional product gates

The current planning targets are:
- Clean-audio WER <= 2%.
- Error-detection precision >= 98%.
- Error-detection recall >= 90%.
- False positive on correct reading <= 1%.
- Error localization accuracy >= 95%.

All are **PROPOSED** and require precise operational definitions and approval. A candidate must also meet license, offline, stability, and device gates. A high uncertain rate is not automatically a failure if it prevents unsafe false classifications, but it must be quantified and acceptable to product stakeholders.

## 8. Test protocol

1. Freeze candidate engine, model artifact, reference dataset, and configuration.
2. Verify model checksum and license metadata.
3. Verify no network endpoint is used during inference.
4. Run identical recordings through each candidate.
5. Keep target passage and reference version identical.
6. Tune thresholds only on a calibration set.
7. Evaluate once on the frozen test set.
8. Compute class-specific metrics and confidence intervals.
9. Review false positives and off-target false accepts with qualified Quran reviewers.
10. Test explicit negative examples: unrelated speech, songs/music, silence/non-speech, a different Quran passage, and partial passage content.
11. Verify the evaluator does not qualify a task solely because speech was detected or a generic speech recognizer produced fluent words.
12. Test real devices, long sessions, battery, memory, and thermal behavior.
13. Publish failures, not only successes.
14. Record reproducible scripts, versions, environment, and results.

Do not simply majority-vote engines. Their errors may be correlated. A combined system is permitted only after incremental benefit is demonstrated on a held-out set and the decision logic preserves UNCERTAIN.


## 9. Boundary: AI evaluation vs distraction-app enforcement

Quran First's app-blocking system is a separate focus-control subsystem. It locks selected distracting apps until a Quran task is completed, then grants a fixed 30-minute elapsed-time unlock window from successful platform unlock and re-locks when that deadline expires, whether or not the targets are used. It is not part of the Quran AI model and must not be inferred from AI confidence.

AI evaluation must separately verify assigned-passage identity, target-word sequence, coverage, and evidence quality. Unrelated speech/music, silence, or a different passage must never be accepted as completion. The evaluator may return CORRECT, INCORRECT, CONTENT_MISMATCH, or UNCERTAIN and must provide score/evidence where supported. After seeing the result, the learner may choose Retry or Finish session. Whether an imperfect but matched INCORRECT attempt may qualify for unlock, and whether the learner must explicitly choose Finish, are **PENDING Product Owner policy decisions**. The benchmark must compare candidate policies using task-qualification precision/recall and off-target false-acceptance tests. CONTENT_MISMATCH and UNCERTAIN must never be treated as verified completion. Numeric scoring and thresholds remain subject to benchmark and Product Owner approval.

App-blocking platform feasibility and enforcement reliability are specified in [02 — Product Requirements](02-product-requirements.md) §12 and [03 — Technical Architecture](03-technical-architecture.md) §12. Do not mix app-blocking reliability metrics with Quran speech-recognition metrics.

## 10. Engine selection gate

An engine may be selected for production only when:
- on-device inference is verified;
- no audio transmission is observed;
- license for code, weights, and reference assets is approved;
- the same benchmark protocol is passed;
- acceptance thresholds are met or deviations explicitly approved;
- device/performance envelope is documented;
- failure modes and uncertain behavior are understood;
- model and reference versions can be pinned and audited.

Until then: Tilawa is a POC candidate, Tasmee a challenger, Muaalem research/reference only.

## 11. Model and engine license checklist

For each engine:
- inspect repository LICENSE and model/weight-specific licenses;
- inspect dataset licenses and redistribution rights;
- inspect model card and third-party asset notices;
- confirm commercial-use allowance if the app may be commercial;
- confirm attribution/share-alike obligations and whether model weights are derivative/share-alike covered;
- pin exact version and checksum;
- document source and date of review;
- obtain legal review where terms are ambiguous.

Never assume code license automatically applies to model weights or training data.

## 12. Source register

| Source | Purpose | Current evidence status |
|---|---|---|
| https://tilawa.dev/ | Tilawa product and documentation | Re-verify current version |
| https://github.com/yazinsai/tilawa | Source/release/model card | Re-verify exact artifact |
| https://github.com/yazinsai/tilawa/blob/main/docs/model-card.md | Reported evaluation and license notes | Claims not independently reproduced |
| https://github.com/Golden-Quran/tasmee-engine | Tasmee source, docs, license | Weight-license review required |
| https://huggingface.co/obadx/muaalem-model-v3_2 | Muaalem model | Deployment and license audit required |
| https://arxiv.org/html/2509.00094v2 | Muaalem/QPS research | Paper protocol-specific |
| https://aclanthology.org/2026.arabicnlp-main.30.pdf | Streaming compression research | Research protocol-specific |
| https://github.com/Abdullah-Haytham/Streaming-and-Compression-Paper | Research implementation | Reproducibility audit required |
| https://aclanthology.org/2025.arabicnlp-sharedtasks.61.pdf | Iqra'Eval shared task context | Not directly comparable to memorization engine benchmarks |
| https://aclanthology.org/2025.arabicnlp-sharedtasks.62.pdf | Hafs2Vec task context | Not directly comparable |

## 13. Deliverables

- candidate audit sheet;
- legal/license matrix;
- reproducible benchmark dataset manifest;
- annotation handbook;
- benchmark runner and pinned configurations;
- per-engine evaluation report;
- device performance report;
- engine selection ADR;
- approved production model manifest.
