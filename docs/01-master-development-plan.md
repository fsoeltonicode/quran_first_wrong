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
| GP-07 | Initial audience is adults using Quran First for self-discipline on their own phones | **CONFIRMED** | No child/guardian or managed-device workflow in the first release |
| GP-08 | Select the first platform only after comparing personal-device app-blocking and local AI feasibility | **PENDING** | Compare Android and iOS before fixing implementation order or framework |
| GP-09 | Personal-device app blocking is best-effort, not an unbypassable hard lock | **CONFIRMED** | Do not require device-owner/MDM provisioning or promise immunity from permission revocation |

## 4. Scope and release framing

### Initial scope

- Recitation practice against a selected surah/ayah or assigned passage.
- On-device audio capture and quality checks.
- On-device recognition/alignment using a Quran-oriented engine.
- Reference matching at ayah and word level where the engine supports it.
- Classification into correct, incorrect, content-mismatch, or uncertain, followed by a separate task-qualification decision.
- Error categories: omission, substitution, insertion, repetition, and sequence deviation.
- Feedback and retry.
- Local practice history and progress.
- Reward eligibility governed by deterministic rules and idempotent persistence.
- Distraction App Blocking: selected apps remain restricted until a Quran task qualifies; a fixed 30-minute elapsed-time window starts after successful platform unlock; targets are automatically re-restricted at expiry.

Feature details and acceptance criteria are in [02 — Product Requirements](02-product-requirements.md).

### Initial audience and platform decisions

- **Audience — CONFIRMED:** adults practicing self-discipline on their own personal phones. Child/guardian, classroom, teacher, and managed-device workflows are not part of the initial release.
- **Platform order — PENDING:** Android vs iOS first release has not been selected. Compare app-blocking reliability, local AI integration, distribution requirements, device coverage, and maintenance cost. Keep core task/evaluation contracts platform-neutral while the decision is open.
- **Android enforcement level — CONFIRMED:** best-effort on an ordinary personal Android device. Do not require device-owner/profile-owner provisioning, MDM, or enterprise enrollment. Clearly disclose that revoking permissions, stopping the service, or using unsupported launch paths can bypass or degrade the restriction.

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
| First implementation platform | Not selected; compare Android and iOS personal devices | **PENDING** |
| Platform-neutral core | Keep task, Quran reference, evaluation, and unlock-window contracts independent of native APIs | **PROPOSED** |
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
7. Decision policy emits CORRECT, INCORRECT, CONTENT_MISMATCH, or UNCERTAIN with evidence and location; task qualification is derived separately.
8. Feedback UI explains the result and offers retry/review.
9. Reward service grants reward only under approved deterministic rules.
10. Local repository stores results and progress.
11. A separate Focus Controller enforces selected-app lock state, consumes only a qualified task-completion event, grants one fixed 30-minute elapsed-time unlock window after the platform confirms unlock, and re-applies restrictions at expiry.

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
| ADR-005 | Use CORRECT / INCORRECT / CONTENT_MISMATCH / UNCERTAIN result states and separate task qualification | **PROPOSED** | Verify assigned content and keep score, learner retry/finish choice, and unlock eligibility distinct |
| ADR-006 | First release platform and implementation order | **PENDING** | Compare Android/iOS personal-device blocker feasibility, offline AI support, distribution constraints, and device coverage before selection |
| ADR-007 | Production AI engine and model version | **PENDING** | Decide after reproducible benchmark and license audit |
| ADR-008 | Distraction App Blocking uses a fixed 30-minute elapsed-time window after successful platform unlock | **CONFIRMED product rule / implementation pending** | No active-use quota; deadline runs even when target apps are not opened |
| ADR-009 | Initial audience is adults practicing self-discipline on personal phones | **CONFIRMED** | Child/guardian and classroom workflows are deferred |
| ADR-010 | Android personal-device blocking is best-effort; managed-device provisioning is not required | **CONFIRMED** | Design for permission revocation and bypass disclosure; validate launcher and notification paths |

### ADR change procedure

For a material decision change, record: context, options, decision, status, consequences, evidence links, owner, and date. Update every affected document and the cross-document traceability matrix.



## 11. Distraction App Blocking, Task-Based Unlock, and Enforcement Reliability

The Product Owner clarified the intended lock system: Quran First restricts selected distracting apps (for example, Instagram) until the learner completes a Quran task. Completion grants temporary access for **30 minutes measured from the moment the platform successfully applies the unlock**. The 30-minute timer runs continuously even if the selected app is never opened or is left unused. At the deadline, selected apps must be locked again automatically, including when a target app remains in the foreground where the OS supports it.

This is an app-blocking/focus-control feature, not app-binary anti-tamper, paid-license activation, a Quran content lock, or an AI-confidence lock.

### Intended product cycle

1. Adult user selects distracting apps on their personal Android device.
2. Selected targets are restricted while the required Quran task is not qualified.
3. If a selected target is opened from its launcher icon or notification, Quran First detects the launch/foreground transition as early as Android permits, displays a blocker surface, and routes to the task activity where supported.
4. The user completes the assigned Quran task; only a qualified completion event can request unlock.
5. After the platform confirms successful unlock, a fixed 30-minute elapsed-time window starts.
6. The clock runs whether or not selected apps are used; at expiry the platform restriction is reapplied.
7. The next task cycle begins with the selected targets restricted again.

### Task result and learner choice

The learner receives an AI score and feedback. The exact task-to-unlock rule remains **PENDING**: Product Owner must decide which evaluation outcomes qualify, whether an imperfect but sufficiently matched recitation can qualify, and whether an explicit Finish action is required. At minimum, unrelated speech/music, a different passage, and unverifiable content must never be treated as completion. Numeric score and coverage thresholds remain TO VALIDATE through benchmark evidence and Product Owner approval.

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

The required quality is **App-Blocking Enforcement Reliability**: whether the OS restriction is applied before task qualification, removed after a qualified task, and restored at the fixed 30-minute deadline. A visible overlay or lock icon is not proof that the target app is actually restricted.

The app must persist the unlock start/deadline, verify platform permission/authorization health, recover the deadline after process death/reboot, and report ENFORCEMENT_DEGRADED when it cannot enforce a policy. Do not claim a hard lock on a platform/device configuration until it is demonstrated by tests.

### Platform capability and limitations

| Platform | Release order | Technical direction | Expected strength / limitation |
|---|---|---|---|
| Android personal device | **Candidate; release order pending** | Usage Access plus a narrowly scoped foreground-app observer and blocker surface/route to Quran First task Activity | Best-effort consumer enforcement; launch redirection may be delayed or limited by OS/OEM behavior. Permissions can be revoked and services stopped. |
| iOS personal device | **Candidate; release order pending** | FamilyControls, FamilyActivityPicker, ManagedSettings shields, and a separately validated expiry path | Native OS shields are available; authorization can be revoked and distribution requires Apple's entitlement approval. |
| Android managed device | **Not required by current product direction** | DevicePolicyManager package suspension is an optional future enterprise direction only | Requires Device Owner/Profile Owner or an authorized delegate; do not make it a dependency of personal-device product. |

Android UsageStatsManager observes usage; it does not itself suspend another package. Android DevicePolicyManager setPackagesSuspended is limited to device/profile owners or an authorized delegate. Google Play requires disclosure, affirmative consent and a declaration for non-accessibility apps using AccessibilityService; the API cannot be used to prevent users disabling/uninstalling the service except in approved parental-control or enterprise contexts. See [UsageStatsManager](https://developer.android.com/reference/android/app/usage/UsageStatsManager), [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager), [Google Play AccessibilityService policy](https://support.google.com/googleplay/android-developer/answer/10964491), and [current Play policy](https://support.google.com/googleplay/android-developer/answer/18977446).

For an iOS candidate, FamilyControls supports individual authorization, FamilyActivityPicker selects apps/sites, and ManagedSettings applies system shields. DeviceActivitySchedule is calendar-based; Apple's intervalDidEnd callback is documented as being invoked when the device is in use outside the scheduled interval, so exact fixed-window re-lock must be validated on-device. Distribution requires Apple's Family Controls entitlement for the app and relevant extensions. See [Family Controls](https://developer.apple.com/documentation/familycontrols), [FamilyActivityPicker](https://developer.apple.com/documentation/familycontrols/familyactivitypicker), [ManagedSettings](https://developer.apple.com/documentation/managedsettings), [DeviceActivitySchedule](https://developer.apple.com/documentation/deviceactivity/deviceactivityschedule), [intervalDidEnd](https://developer.apple.com/documentation/deviceactivity/deviceactivitymonitor/intervaldidend%28for%3A%29), and [Family Controls distribution entitlement](https://developer.apple.com/documentation/familycontrols/requesting-the-family-controls-entitlement).

### Non-negotiable behavior and tests

- The blocker surface must be paired with target-app detection, task routing, and enforcement-health checks; an overlay by itself is not proof that the target remains restricted.
- Only a qualified task creates one unlock grant; retries/callbacks cannot duplicate grants.
- The fixed 30-minute expiry persists across app process death and device restart.
- At expiry, the restriction is reapplied even if the target remains foreground, where the platform supports it.
- The app must test launches from launcher, recents, notification, deep link, and browser/website alternatives in the declared scope.
- Test permission revocation, app force-stop, reboot, screen off/on, OEM battery management, and OS updates.
- Define a relock latency target per platform only after POC testing.
- Report enforcement pass rate, missed blocks/unlocks, false blocks, unlock-window accounting errors, and relock latency.
- Do not claim 100% unbypassable enforcement on ordinary Android personal devices until proven and policy-approved.

## 12. Open questions / required inputs

1. Select the first-release platform (Android or iOS, potentially staged) after comparing blocker feasibility and offline AI integration.
2. Confirm minimum supported OS versions, device tiers, and target-device matrix for the selected platform.
3. Confirm whether the first release blocks only selected apps or also websites/browser domains; website scope remains pending.
4. Prove 30-minute deadline recovery across process death/reboot and define safe behavior for manual clock changes without claiming tamper-proof timing.
5. Decide whether separate selected-app groups may have independent unlock windows and how partial platform unlock success is reconciled.
6. Approve the task-to-unlock policy: which evaluation outcomes may qualify, whether imperfect-but-matched recitations can qualify, and whether an explicit Finish action is required. Always reject unrelated/mismatched or unverifiable content.
7. Validate the score scale, target-passage identification threshold, minimum completion/coverage threshold, and sequence requirements.
8. Decide emergency override, daily limits, and whether any unused time can carry forward.
9. Define user-facing behavior when a required platform permission/authorization is revoked or the blocker service stops.
10. Confirm the app framework/runtime based on offline AI, native APIs of the selected platform, audio streaming, local storage, testing, and team capability.
11. Confirm account/backend need without violating local inference/audio constraints.
12. Approve exact reward rules, limits, and anti-duplication behavior.
13. Approve provisional AI accuracy targets after the first benchmark.
14. Decide whether tajweed belongs in a separately validated later module.

## 13. Cross-document navigation

- Product behavior: [02 — PRD](02-product-requirements.md)
- Implementation and data architecture: [03 — Technical Architecture](03-technical-architecture.md)
- Engine evidence and testing: [04 — AI Research & Benchmark](04-ai-engine-research-benchmark.md)
- Quran text, data, and privacy: [05 — Reference, Data & Security](05-quran-reference-data-security.md)
- Sequencing and exit gates: [06 — Development Roadmap](06-development-testing-release-roadmap.md)
- P0 platform feasibility and decision gate: [07 — P0 Platform and Blocker Feasibility](07-p0-platform-feasibility.md)

## 14. Baseline caveat

This plan is the initial SSOT baseline for a greenfield project. The application source code has not yet been created; the repository currently contains project documentation. Framework/platform, backend needs, and secondary features remain **PENDING** until selected or approved.
