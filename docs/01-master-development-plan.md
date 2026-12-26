# 01 — Quran First Master Development Plan

- Document ID: QF-MDP-001
- Status: **BASELINE DRAFT — approval required**
- Version: 0.1.0
- Last updated: 2026-12-26
- Owner: Product Owner (user)
- Authority: This is the governing document for all Quran First specifications.

## 1. Purpose

This plan establishes a traceable, evidence-led development baseline for Quran First. It combines product intent, technical direction, quality expectations, delivery stages, and decision governance so future work follows written requirements rather than conversational memory.

This baseline is derived from the project decisions and research summary available at the time of writing. It is not a verbatim transcript and does not claim that unverified product features already exist.

## 2. Product vision

**PROPOSED:** Quran First is a Quran learning application whose recitation-assessment capability helps a learner practice memorization by comparing locally captured recitation with a validated Quran reference and identifying likely word-level deviations.

The initial capability focuses on memorization correctness and word sequence, not on claiming comprehensive tajweed certification.

### Product outcomes

1. Help learners practice and review Quran memorization.
2. Identify likely omissions, substitutions, insertions, repetitions, and sequence deviations.
3. Explain where a detected deviation occurred so the learner can retry or review.
4. Avoid penalizing a learner when audio or model evidence is insufficient.
5. Preserve user privacy by performing AI inference on-device.

### Non-goals for the first release

- Cloud-based speech recognition or cloud inference.
- Uploading learner audio for processing.
- Claiming full tajweed assessment without validated rules and evidence.
- Treating model confidence as a religious ruling or definitive judgment.
- Selecting a production engine solely from vendor-reported benchmark figures.
- Expanding beyond the initial Hafs 'an 'Asim scope before the first scope is validated.

## 3. Governing principles

| ID | Principle | Status | Consequence |
|---|---|---|---|
| GP-01 | AI inference and audio evaluation must be local/offline | **CONFIRMED** | No cloud inference, audio upload, or cloud fallback |
| GP-02 | Memorization and word-sequence correctness is the first priority | **CONFIRMED** | Benchmark word/sequence errors before advanced tajweed |
| GP-03 | Initial riwayah is Hafs 'an 'Asim | **CONFIRMED** | Reference and test corpus must explicitly match this scope |
| GP-04 | Large models are acceptable if they materially improve accuracy and fit target devices | **CONFIRMED** | Model size is a trade-off, not a hard exclusion |
| GP-05 | Product decisions must be traceable and evidence-based | **PROPOSED** | Maintain status labels, benchmarks, and ADRs |
| GP-06 | Low-quality or ambiguous audio must not be force-classified as incorrect | **PROPOSED** | Use an UNCERTAIN outcome and retry path |

## 4. Scope and release framing

### Initial scope

- Recitation practice against a selected surah/ayah or assigned passage.
- On-device audio capture and quality checks.
- On-device recognition/alignment using a Quran-oriented engine.
- Reference matching at ayah and word level where the engine supports it.
- Classification into correct, incorrect, or uncertain.
- Error categories: omission, substitution, insertion, repetition, and sequence deviation.
- Feedback and retry.
- Local practice history and progress.
- Reward eligibility governed by deterministic rules and idempotent persistence.

Feature details and acceptance criteria are in [02 — Product Requirements](02-product-requirements.md).

### Explicitly deferred / pending

- Full tajweed scoring and pedagogical explanations.
- Additional riwayat.
- Cloud account synchronization or multi-device sync.
- Social, classroom, teacher, and guardian workflows.
- Exact backend and account architecture.
- Final UI design and platform coverage.
- Production AI engine selection.

Items above must not be represented as committed features until the Product Owner approves them.

## 5. Current technology direction

| Area | Baseline | Status |
|---|---|---|
| Initial recitation tradition | Hafs 'an 'Asim | **CONFIRMED** |
| AI execution | On-device/offline | **CONFIRMED** |
| Main quality priority | Memorization + exact word order | **CONFIRMED** |
| Leading POC candidate | Tilawa v6 | **PROPOSED** |
| Challenger | Golden Quran Tasmee Engine | **PROPOSED** |
| Research/reference engine | Quran Muaalem | **PROPOSED** |
| App framework | Not selected; greenfield project | **PENDING selection** |
| Native integration strategy | Depends on actual app stack and SDK support | **PENDING** |
| Local database | Local persistence required; technology not selected | **PENDING** |
| Backend | Not specified; must not receive audio/inference | **PENDING** |
| Production model | Must be selected after reproducible benchmark and license review | **PENDING** |

See [03 — Technical Architecture](03-technical-architecture.md), [04 — AI Research & Benchmark](04-ai-engine-research-benchmark.md), and [05 — Reference, Data & Security](05-quran-reference-data-security.md).

## 6. Quality strategy and provisional targets

The product must distinguish **recognition error**, **alignment/localization error**, **decision error**, and **tajweed-rule error**. A high score on one metric does not establish overall correctness.

The following are proposed internal acceptance targets, not measured performance or vendor guarantees:

| Metric | Provisional target | Status / notes |
|---|---:|---|
| Word Error Rate on clean, in-scope audio | <= 2% | **PROPOSED**; define aggregation and test split |
| Error-detection precision | >= 98% | **PROPOSED**; report confidence interval and class breakdown |
| Error-detection recall | >= 90% | **PROPOSED**; report per error type |
| False-positive rate on clean correct recitation | <= 1% | **PROPOSED**; also report false alarms per session/minute |
| Error localization accuracy | >= 95% | **PROPOSED**; define word/ayah tolerance |
| Uncertain outcome rate | Report, do not hide | **PROPOSED**; stratify by audio quality and learner level |

No model passes based on a single aggregate metric. See the complete protocol in [04 — AI Research & Benchmark](04-ai-engine-research-benchmark.md).

## 7. System-level architecture

The logical flow is:

1. Learner chooses a passage and recitation task.
2. Quran Reference service loads the approved local reference and token sequence.
3. Audio Capture obtains microphone frames locally.
4. Audio Quality checks clipping, silence, noise, and insufficient speech.
5. Local AI Engine performs recognition/streaming inference and exposes recognized units, timestamps, and uncertainty if supported.
6. Alignment and Evaluation compare the recognized sequence with the selected target.
7. Decision policy emits CORRECT, INCORRECT, or UNCERTAIN with evidence and location.
8. Feedback UI explains the result and offers retry/review.
9. Reward service grants reward only under approved deterministic rules.
10. Local repository stores results and progress.

This is a logical architecture, not a framework-specific implementation design. See [03](03-technical-architecture.md).

## 8. Delivery roadmap and stage gates

| Phase | Objective | Exit gate |
|---|---|---|
| 0 — Greenfield technical foundation | Confirm MVP scope, choose platform/framework, define system boundaries, and bootstrap the application repository/build/test baseline | Approved stack and scope; clean app shell builds and automated checks run |
| 1 — Engine and license audit | Reproduce candidate setup, verify truly offline operation, inspect model/data licenses | At least one legally usable POC candidate |
| 2 — Quran reference foundation | Establish canonical Hafs text and stable surah/ayah/word identifiers | Reference corpus validated and versioned |
| 3 — Recognition POC | Capture audio locally and compare target passage with recognized output | End-to-end POC with traceable outputs |
| 4 — Benchmark | Run identical labeled corpus through candidates | Benchmark report with per-class metrics and failure analysis |
| 5 — Product integration | Integrate selected engine and evaluation policy into the application codebase established in Phase 0 | Product acceptance tests pass |
| 6 — Local progress/reward | Implement local history and idempotent reward rules | No duplicate reward; uncertain does not penalize |
| 7 — Device/performance validation | Test device tiers, long sessions, memory, battery, offline behavior | Device matrix and performance limits approved |
| 8 — Release readiness | Security, privacy, reference integrity, QA, accessibility, legal, and operational checks | Explicit release approval |

Detailed tasks and dependencies are in [06 — Roadmap](06-development-testing-release-roadmap.md).

## 9. Decision and evidence labels

Every nontrivial statement in this documentation uses one of these labels:

- **CONFIRMED** — explicitly agreed by the Product Owner.
- **PROPOSED** — recommended design; not yet approved.
- **TO VALIDATE** — a factual or performance claim requiring independent verification.
- **PENDING** — required information or decision is not yet available.
- **DEPRECATED** — replaced by a later documented decision; retained for history.

A vendor claim remains **TO VALIDATE** even if copied accurately from a model card or paper.

## 10. Architecture Decision Records (initial)

| ADR | Decision | Status | Rationale / follow-up |
|---|---|---|---|
| ADR-001 | All AI inference and audio evaluation run locally; no cloud fallback | **CONFIRMED** | Privacy and explicit offline requirement |
| ADR-002 | Initial recitation scope is Hafs 'an 'Asim | **CONFIRMED** | Constrain reference data and benchmark |
| ADR-003 | Optimize first for memorization and word order | **CONFIRMED** | Primary product value |
| ADR-004 | Tilawa v6 leads initial POC; Tasmee is challenger; Muaalem is research reference | **PROPOSED** | Must pass license, device, and benchmark gates |
| ADR-005 | Use CORRECT / INCORRECT / UNCERTAIN decision states | **PROPOSED** | Reduce false accusations when evidence is inadequate |
| ADR-006 | App framework, target platforms, and integration architecture | **PENDING** | Select deliberately for offline inference, audio streaming, device coverage, maintainability, and testing |
| ADR-007 | Production AI engine and model version | **PENDING** | Decide after reproducible benchmark and license audit |

### ADR change procedure

For a material decision change, record: context, options, decision, status, consequences, evidence links, owner, and date. Update every affected document and the cross-document traceability matrix.

## 11. Lock, Unlock, and Reliability Lock — unresolved product domain

The Lock/Unlock system and Reliability Lock were identified by the Product Owner as part of the intended product concept, but their exact behavior has not yet been documented or approved. They are therefore mandatory discovery items, not implementation assumptions.

At minimum, product discovery must establish:
- **Lock scope:** what is lockable (for example passage/content, learning stage, assessment attempt, feature, account, or another resource).
- **Lock authority:** whether a lock is triggered by system policy, learner action, teacher/admin action, or a combination.
- **Lock triggers:** which events and criteria create or maintain a lock.
- **Unlock conditions:** what evidence, action, role, or policy version permits unlocking.
- **Reliability Lock semantics:** whether this is an AI-evaluation reliability gate, a learning/content progression lock, a protection against repeated unreliable evaluations, or another distinct mechanism. Do not conflate these concepts without Product Owner confirmation.
- **State lifecycle:** states, valid transitions, timeout/expiry, retries, manual override, and recovery.
- **Persistence and audit:** local/offline behavior, policy version, event history, idempotency, and tamper/failure handling.
- **Learner feedback:** what the learner sees, what action is available, and how to avoid unfair penalties.

**Status:** PENDING definition. See [02 — Product Requirements](02-product-requirements.md), [03 — Technical Architecture](03-technical-architecture.md), [04 — AI Research & Benchmark](04-ai-engine-research-benchmark.md), and [06 — Development Roadmap](06-development-testing-release-roadmap.md).

## 12. Open questions / required inputs

1. Select target platforms and minimum supported OS/device tiers.
2. Select the application framework and runtime based on offline AI integration, audio capture/streaming, local storage, maintainability, and delivery needs.
3. Define the initial application skeleton, build system, test strategy, and repository layout before feature implementation.
3. Confirm whether app accounts, server backend, or sync are required; audio and AI inference remain local regardless.
4. Define learner roles and any teacher/parent workflows.
5. Approve or revise provisional quality targets after first benchmark.
6. Determine whether Quran First assesses only memorization accuracy initially or includes a separately validated tajweed module.
7. Confirm exact reward rules, limits, and anti-duplication behavior.
8. Define the intended Lock/Unlock and Reliability Lock behavior, including what is locked, triggers, unlock criteria, override authority, and failure/recovery rules.
8. Approve the canonical Quran text source and redistribution conditions.

## 13. Cross-document navigation

- Product behavior: [02 — PRD](02-product-requirements.md)
- Implementation and data architecture: [03 — Technical Architecture](03-technical-architecture.md)
- Engine evidence and testing: [04 — AI Research & Benchmark](04-ai-engine-research-benchmark.md)
- Quran text, data, and privacy: [05 — Reference, Data & Security](05-quran-reference-data-security.md)
- Sequencing and exit gates: [06 — Development Roadmap](06-development-testing-release-roadmap.md)

## 14. Baseline caveat

This plan is the initial SSOT baseline for a greenfield project. The application source code has not yet been created; the repository currently contains project documentation. Framework/platform, backend needs, and secondary features remain **PENDING** until selected or approved.
