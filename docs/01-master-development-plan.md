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
| 0 — Greenfield technical foundation | Confirm MVP scope, choose platform/framework, define system boundaries, threat model, app protection requirements, and bootstrap repository/build/test baseline | Approved stack, threat model, protection policy, and clean app shell |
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
| ADR-008 | Application protection / integrity / license enforcement | **PENDING** | Select native, store-compliant, layered protection and offline grace policy after threat-model and platform review |

### ADR change procedure

For a material decision change, record: context, options, decision, status, consequences, evidence links, owner, and date. Update every affected document and the cross-document traceability matrix.


## 11. Application Protection, Integrity, and Lock/Unlock

The Product Owner clarified that “application lock” refers to protection and trust controls for the Quran First application itself—not locking Quran lessons or gating AI evaluation because of uncertain recitation.

The product/security domain includes:
- **App integrity:** assess whether the installed application is authentic and has not been modified.
- **Anti-tampering / anti-cloning:** raise the cost of unauthorized binary modification, repackaging, and redistribution.
- **License / entitlement:** determine whether the current installation/user has a valid right to use any protected functionality, if licensing or paid features are part of the business model.
- **Lock / unlock enforcement:** allow, limit, or deny protected actions based on verified app integrity and entitlement policy.
- **Recovery:** provide a safe path when checks fail due to network outages, unsupported devices, false positives, reinstall, or store-service disruption.

**Status:** the need for an application-level protection system is acknowledged; exact policy, business model, enforcement severity, and offline grace rules are **PENDING**. No final lock mechanism has been selected.

### Governing security principles

1. A visual overlay is not a security boundary. Use native platform mechanisms and enforce access in application/service boundaries.
2. Do not use Android `SYSTEM_ALERT_WINDOW` or cross-app overlays as the app-protection mechanism. Any lock UI should be an ordinary in-app screen/dialog.
3. Do not embed reusable secrets, private signing keys, or master license keys in the app binary.
4. Treat local obfuscation, checksum checks, root/jailbreak signals, and anti-debug signals as defense-in-depth signals, not proof that an app is secure.
5. Keep AI inference and learner audio local. Integrity/entitlement verification may exchange app/device attestation and purchase/entitlement metadata with platform services or a minimal verification backend; it must never transmit recitation audio or transcripts.
6. Separate a failed/unknown integrity check from a confirmed invalid license or confirmed tampered binary. Temporary network failure must not automatically destroy user data or permanently lock legitimate users out.
7. If the app sells digital functionality/content, apply the relevant store payment rules (Google Play Billing / Apple In-App Purchase, subject to current program exceptions).

### Platform-aligned direction (proposed, not final)

- **Android / Google Play:** Play App Signing, standard Android app hardening, and Play Integrity API for app/account/device integrity signals. Google documents that integrity tokens are verified by the developer's backend; do not treat a client-only verdict as trusted. See [Play Integrity overview](https://developer.android.com/google/play/integrity/overview) and [Play Integrity in Play Console](https://support.google.com/googleplay/android-developer/answer/11395166).
- **iOS / App Store:** Apple's code-signing/distribution controls and App Attest / DeviceCheck where appropriate. App Attest uses a server-validated attestation/assertion flow and is not available on every device; unsupported devices need a documented fallback. See [Establishing app integrity](https://developer.apple.com/documentation/DeviceCheck/establishing-your-app-s-integrity) and [DeviceCheck](https://developer.apple.com/documentation/DeviceCheck).
- **Shared app layer:** an entitlement/access manager with signed, versioned local entitlement state, secure platform storage, explicit expiry/grace policy, and auditable transitions.
- **UI:** in-app lock/recovery experience only; it is presentation, not the protection mechanism.

### Critical offline trade-off

Strong platform attestation and central license revocation depend on platform services and/or online server verification. A fully air-gapped app cannot reliably prove to itself that its own binary has not been modified, nor can it receive immediate revocation. The product must explicitly choose between:
- **offline-first with periodic verification:** one-time/occasional online validation, signed local entitlement, and a bounded offline grace period; or
- **never-online operation:** weaker best-effort local anti-tampering, no dependable central revocation, and no claim of strong app authenticity.

This choice does not change the confirmed rule that AI inference and recitation audio remain local.

### Store acceptance considerations

The use of official platform integrity APIs is a normal security design direction, but it does not guarantee store approval. Final acceptance depends on complete app behavior, permissions, privacy disclosures, payment flow, SDK behavior, and current policies. Apple requires public APIs used for their intended purposes and restricts downloaded code that changes app functionality; digital feature unlocks generally fall under its In-App Purchase rules. Google Play similarly requires Play Billing for digital goods/features unless an exception applies. Review current policies during implementation:
- [Apple App Review Guidelines — 2.5 and 3.1](https://developer.apple.com/app-store/review/guidelines/)
- [Google Play Payments policy](https://support.google.com/googleplay/android-developer/answer/10281818)

## 12. Open questions / required inputs

## 12. Open questions / required inputs

1. Select target platforms and minimum supported OS/device tiers.
2. Select the application framework and runtime based on offline AI integration, audio capture/streaming, local storage, maintainability, and delivery needs.
3. Define the initial application skeleton, build system, test strategy, and repository layout before feature implementation.
3. Confirm whether app accounts, server backend, or sync are required; audio and AI inference remain local regardless.
4. Define learner roles and any teacher/parent workflows.
5. Approve or revise provisional quality targets after first benchmark.
6. Determine whether Quran First assesses only memorization accuracy initially or includes a separately validated tajweed module.
7. Confirm exact reward rules, limits, and anti-duplication behavior.
8. Define the app protection threat model: casual copying, repackaging, modified APK/IPA, license sharing, rooted/jailbroken devices, or unauthorized premium access.
9. Decide whether Quran First is free, paid upfront, subscription-based, or has paid digital features; this determines compliant store billing and entitlement handling.
10. Decide the permitted online verification cadence and offline grace period for app integrity/license checks, without sending audio or AI inference to cloud.
11. Approve the app lock response policy: warn, limit protected functions, block only sensitive actions, or lock the app after confirmed evidence; define false-positive recovery.
8. Approve the canonical Quran text source and redistribution conditions.

## 13. Cross-document navigation

- Product behavior: [02 — PRD](02-product-requirements.md)
- Implementation and data architecture: [03 — Technical Architecture](03-technical-architecture.md)
- Engine evidence and testing: [04 — AI Research & Benchmark](04-ai-engine-research-benchmark.md)
- Quran text, data, and privacy: [05 — Reference, Data & Security](05-quran-reference-data-security.md)
- Sequencing and exit gates: [06 — Development Roadmap](06-development-testing-release-roadmap.md)

## 14. Baseline caveat

This plan is the initial SSOT baseline for a greenfield project. The application source code has not yet been created; the repository currently contains project documentation. Framework/platform, backend needs, and secondary features remain **PENDING** until selected or approved.
