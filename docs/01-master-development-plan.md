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
6. Support focused Quran practice by locking user-selected distracting apps until a Quran task is completed, granting a finite usage allowance, and automatically re-locking when the allowance is consumed.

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
- Distraction App Blocking: selected apps remain restricted until task completion; a bounded usage quota is granted; targets are automatically re-locked when the quota is consumed.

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
11. A separate Focus Controller enforces selected-app lock state, consumes verified task-completion events, grants temporary usage quota, and re-applies restrictions when the quota is exhausted.

This is a logical architecture, not a framework-specific implementation design. See [03](03-technical-architecture.md).

## 8. Delivery roadmap and stage gates

| Phase | Objective | Exit gate |
|---|---|---|
| 0 — Greenfield product and platform foundation | Confirm MVP scope, choose platform/framework, prove app-blocking feasibility on target OS versions, and bootstrap repository/build/test baseline | Approved stack, blocker feasibility evidence, app-blocking policy, and clean app shell |
| 1 — Engine and license audit | Reproduce candidate setup, verify truly offline operation, inspect model/data licenses | At least one legally usable POC candidate |
| 2 — Quran reference foundation | Establish canonical Hafs text and stable surah/ayah/word identifiers | Reference corpus validated and versioned |
| 3 — Recognition POC | Capture audio locally and compare target passage with recognized output | End-to-end POC with traceable outputs |
| 4 — Benchmark | Run identical labeled corpus through candidates | Benchmark report with per-class metrics and failure analysis |
| 5 — Product integration | Integrate selected engine and evaluation policy into the application codebase established in Phase 0 | Product acceptance tests pass |
| 6 — Local progress, task unlock, 30-minute re-lock, and reward | Implement local history, fixed unlock windows, automatic re-lock, and idempotent reward rules | Unlock expires after 30 elapsed minutes; no duplicate reward; uncertain does not penalize |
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
| ADR-008 | Distraction App Blocking and task-based unlock | **CONFIRMED product intent / implementation pending** | Lock selected apps until task completion; grant finite usage quota; automatically re-lock on exhaustion; validate per-platform reliability |

### ADR change procedure

For a material decision change, record: context, options, decision, status, consequences, evidence links, owner, and date. Update every affected document and the cross-document traceability matrix.



## 11. Distraction App Blocking, Task-Based Unlock, and Enforcement Reliability

The Product Owner clarified the intended lock system: Quran First restricts selected distracting apps (for example, Instagram) until the learner completes a Quran task. Completion grants temporary access for **30 minutes measured from the moment the platform successfully applies the unlock**. The 30-minute timer runs continuously even if the selected app is never opened or is left unused. At the deadline, selected apps must be locked again automatically, including when a target app remains in the foreground where the OS supports it.

This is an app-blocking/focus-control feature, not app-binary anti-tamper, paid-license activation, a Quran content lock, or an AI-confidence lock.

### Intended product cycle

1. User selects distracting apps and optionally related websites.
2. Selected targets are LOCKED while the required Quran task is incomplete.
3. Quran First records a valid task-completion event according to approved task rules.
4. The system grants one temporary unlock allowance.
5. The quota tracker counts usage.
6. When remaining quota reaches zero, the platform restriction is reapplied.
7. The next task cycle begins with the selected targets locked again.

### Confirmed unlock-window semantics

- Duration: **30 minutes**.
- Start: the moment the selected targets are successfully unblocked by the platform, not merely when the Quran task is marked complete or a button is tapped.
- Clock: fixed elapsed-time window. The countdown runs continuously, whether or not Instagram or another selected app is opened.
- Pause: not supported. Leaving the target app, locking the screen, or not using the phone does not pause or extend the window.
- Expiry: `expires_at = unlock_applied_at + 30 minutes`.
- At expiry: reapply the platform restriction to the selected target set.
- A failed unlock must not consume the 30-minute allowance.
- All apps in one selected target set receive the same unlock deadline for that grant. Whether multiple policy groups can have independent windows is **PENDING**.

The Product Owner has confirmed the 30-minute elapsed-time definition. Timer persistence across process death/reboot and defense against user wall-clock manipulation remain technical reliability requirements to prove, not assumptions.

### Enforcement reliability

The required quality is **App-Blocking Enforcement Reliability**: whether the OS restriction is applied before task completion, removed after valid task completion, and restored when quota is consumed. A visible overlay or lock icon is not proof that the target app is actually restricted.

The app must persist the unlock start/deadline, verify platform permission/authorization health, recover the deadline after process death/reboot, and report ENFORCEMENT_DEGRADED when it cannot enforce a policy. Do not claim a hard lock on a platform/device configuration until it is demonstrated by tests.

### Platform capability and limitations

| Platform mode | Technical direction | Expected strength / limitation |
|---|---|---|
| iOS personal device | FamilyControls authorization, FamilyActivityPicker, ManagedSettings shield, DeviceActivity usage thresholds | OS-managed shield and system usage monitoring. Individual authorization is user-approved and can be revoked. App Store distribution requires Apple's Family Controls entitlement approval for the app and relevant extensions. |
| Android personal device | UsageStatsManager plus a narrowly scoped foreground-app detection/blocking approach; AccessibilityService may be evaluated subject to policy review and user consent | Best-effort consumer enforcement. Ordinary apps do not have a general API to suspend arbitrary third-party packages. Permissions may be revoked and services stopped/uninstalled. |
| Android managed device | DevicePolicyManager package suspension for Device Owner/Profile Owner or authorized delegate | Stronger OS-level suspension, but requires managed-device provisioning and is not the normal consumer install-from-Play path. |

Android UsageStatsManager observes usage; it does not itself suspend another package. Android DevicePolicyManager setPackagesSuspended is limited to device/profile owners or an authorized delegate. Google Play requires disclosure, affirmative consent and a declaration for non-accessibility apps using AccessibilityService; the API cannot be used to prevent users disabling/uninstalling the service except in approved parental-control or enterprise contexts. See [UsageStatsManager](https://developer.android.com/reference/android/app/usage/UsageStatsManager), [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager), [Google Play AccessibilityService policy](https://support.google.com/googleplay/android-developer/answer/10964491), and [current Play policy](https://support.google.com/googleplay/android-developer/answer/18977446).

On iOS, FamilyControls provides individual authorization, FamilyActivityPicker selects apps/sites, ManagedSettings applies system shields, and DeviceActivity events can notify an extension when selected app usage crosses a threshold. Distribution requires Apple's Family Controls entitlement approval for the app and relevant extensions. See [AuthorizationCenter](https://developer.apple.com/documentation/familycontrols/authorizationcenter), [FamilyActivityPicker](https://developer.apple.com/documentation/familycontrols/familyactivitypicker), [ManagedSettings ShieldSettings](https://developer.apple.com/documentation/managedsettings/shieldsettings), [DeviceActivity threshold](https://developer.apple.com/documentation/deviceactivity/deviceactivityevent/threshold), and [Family Controls distribution entitlement](https://developer.apple.com/documentation/familycontrols/requesting-the-family-controls-entitlement).

### Non-negotiable behavior and tests

- The blocker must use platform-supported controls, not merely a dismissible overlay.
- A verified task completion creates exactly one unlock grant; retries/callbacks cannot duplicate quota.
- Quota persists across app process death and device restart.
- At quota exhaustion, the restriction is reapplied even if the target remains foreground, where the platform supports it.
- The app must test launches from launcher, recents, notification, deep link, and browser/website alternatives in the declared scope.
- Test permission revocation, app force-stop, reboot, screen off/on, OEM battery management, and OS updates.
- Define a relock latency target per platform only after POC testing.
- Report enforcement pass rate, missed blocks/unlocks, false blocks, quota-accounting error, and relock latency.
- Do not claim 100% unbypassable enforcement on ordinary Android personal devices until proven and policy-approved.

## 12. Open questions / required inputs

1. Which platforms are in the first release: Android, iOS, or both? What minimum OS versions and device tiers are supported?
2. What is the exact target scope: individual apps such as Instagram, app categories, websites such as instagram.com, or all of these?
3. Confirmed: the unlock period is 30 elapsed minutes from successful platform unlock; decide how deadline integrity is preserved across device reboot and manual clock changes.
4. Confirm whether one selected target set shares one common expiry deadline (recommended) and whether separate target groups may have independent windows.
5. What event counts as a completed Quran task and is a fully CORRECT result required, or are other completion policies permitted?
6. Can unused quota carry over? Is there a daily cap, a maximum number of unlock cycles, or an emergency/manual override?
7. What should happen when the user revokes Usage Access/Accessibility permission on Android or FamilyControls authorization on iOS?
8. Which app-blocking enforcement level is acceptable on Android personal devices: best-effort consumer blocking, or is managed-device provisioning acceptable?
9. Confirm the application framework and runtime based on offline AI, native app-blocking APIs, audio streaming, local storage, testing, and team capability.
10. Confirm whether accounts, backend services, or synchronization are required; Quran audio and AI inference remain local.
11. Confirm learner roles and any teacher/parent workflows.
12. Approve or revise provisional AI accuracy targets after the first benchmark.
13. Decide whether initial scope includes only memorization accuracy or a separately validated tajweed module.
14. Confirm exact reward rules, limits, and anti-duplication behavior.

## 13. Cross-document navigation

- Product behavior: [02 — PRD](02-product-requirements.md)
- Implementation and data architecture: [03 — Technical Architecture](03-technical-architecture.md)
- Engine evidence and testing: [04 — AI Research & Benchmark](04-ai-engine-research-benchmark.md)
- Quran text, data, and privacy: [05 — Reference, Data & Security](05-quran-reference-data-security.md)
- Sequencing and exit gates: [06 — Development Roadmap](06-development-testing-release-roadmap.md)

## 14. Baseline caveat

This plan is the initial SSOT baseline for a greenfield project. The application source code has not yet been created; the repository currently contains project documentation. Framework/platform, backend needs, and secondary features remain **PENDING** until selected or approved.
