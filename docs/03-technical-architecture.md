# 03 — Technical Architecture & Database Design

- Document ID: QF-TAD-001
- Status: **GREENFIELD REFERENCE ARCHITECTURE — technology selection pending**
- Version: 0.1.0
- Authority: Subordinate to [01 — Master Development Plan](01-master-development-plan.md)

## 1. Purpose

Define a framework-neutral architecture for offline recitation assessment. Quran First has no application source code yet; this is a greenfield build. The repository currently contains the SSOT documentation only. No Flutter, native Android, iOS, web, backend, or database stack is assumed.

## 2. Architecture constraints

- AI inference and audio evaluation run locally (**CONFIRMED**).
- No audio upload and no cloud inference (**CONFIRMED**).
- Hafs 'an 'Asim is the initial reference scope (**CONFIRMED**).
- Word and sequence correctness takes priority (**CONFIRMED**).
- Model size may be large where device requirements and accuracy justify it (**CONFIRMED**).
- Android personal devices are the first implementation target; prepare platform-neutral core contracts for a later iOS implementation (**CONFIRMED**).
- Initial audience is adults practicing self-discipline on their own personal phones (**CONFIRMED**).
- Android app blocking is best-effort; device-owner/MDM provisioning is not required for the initial release (**CONFIRMED**).
- The application framework/runtime remains **PENDING** selection.

## 3. Logical component map

```mermaid
flowchart TD
  UI[Quran First UI] --> Session[Practice Session Coordinator]
  Session --> Ref[Local Quran Reference]
  Session --> Audio[Local Audio Capture]
  Audio --> Quality[Audio Quality Gate]
  Quality --> Engine[On-device AI Engine]
  Engine --> Align[Word / Ayah Alignment]
  Ref --> Align
  Align --> Policy[Evaluation Decision Policy]
  Policy --> Feedback[Feedback and Retry UI]
  Policy --> Reward[Reward Eligibility]
  Policy --> History[Local History Repository]
  Reward --> History
  History --> UI
```

## 4. Component responsibilities

| Component | Responsibility | Boundary |
|---|---|---|
| Practice Session Coordinator | Lifecycle, target passage, session IDs, cancellation | No speech recognition logic |
| Quran Reference Repository | Load validated reference version and word IDs | Read-only during evaluation |
| Audio Capture | Microphone frames, timestamps, permission | Never uploads data |
| Audio Quality Gate | Silence, clipping, level/noise indicators | Cannot decide Quran correctness |
| AI Engine Adapter | Load model, stream audio, expose engine output | Encapsulates vendor SDK |
| Alignment Engine | Map recognized units to expected word sequence | Preserve ambiguity |
| Evaluation Policy | Correct/incorrect/uncertain decision | Versioned thresholds/rules |
| Feedback Presenter | Render result and retry guidance | Must not fabricate engine evidence |
| Reward Service | Compute eligibility and issue idempotently | No duplicate rewards |
| Local Persistence | Sessions, outcomes, progress, model/reference versions | Local-first |
| Diagnostics | Non-content operational diagnostics | Must not log raw audio or Quran content tied to identity without approval |
| Focus Policy Repository | Selected apps/sites, task gate, fixed unlock-window duration, and policy version | Only user-selected targets; minimum app-usage data |
| Task Completion Adapter | Accepts a verified Quran task-completion event | Idempotent; no UI-only unlock bypass |
| Unlock Grant Service | Creates a 30-minute elapsed-time grant after successful platform unlock | One grant per task/session/policy |
| Unlock Window Ledger | Persists unlock-applied time, fixed expiry, and grant state | Recover same deadline after process death/reboot |
| Expiry Scheduler/Reconciler | Schedules deadline callback and reconciles lock state at expiry | Must work independently of Quran First UI where OS permits |
| Platform App Blocking Adapter | Applies/removes restrictions using OS-supported APIs | Platform capability and reliability differ |
| Enforcement Health Monitor | Detects revoked permission/authorization and state drift | Never report LOCKED if enforcement is inactive |

## 5. AI engine adapter contract

The app must depend on an internal adapter interface rather than a vendor SDK directly.

Illustrative language-neutral contract:

```text
load(modelManifest, localModelAssets) -> EngineLoadResult
startSession(targetReference, options) -> EngineSession
acceptAudioFrame(frame, timestamp) -> PartialRecognition
finishSession() -> FinalRecognition
cancelSession() -> void
capabilities() -> EngineCapabilities
dispose() -> void
```

The adapter should expose, when supported:

- recognized token/phoneme sequence;
- timestamps or alignment spans;
- partial and final outputs;
- engine confidence or uncertainty fields with documented semantics;
- model/version metadata;
- supported riwayah and input format;
- latency and runtime diagnostics;
- explicit capability limitations.

The adapter must not translate an unsupported output into a confident Quran word error.

### Candidate integration

- Tilawa v6: leading POC candidate because the research notes describe an on-device streaming Quran recitation engine and mobile SDK. Exact artifact, model bundle, API behavior, SDK compatibility, and license must be re-verified.
- Tasmee Engine: challenger; native C/CTC path described in repository research. Validate wrapper stability, streaming behavior, language/runtime compatibility, and weight license.
- Quran Muaalem: research/reference candidate; large research model and training/data conditions require separate feasibility and license audit.
- No candidate is production-selected.

## 6. Evaluation pipeline and state contract

1. Load local reference passage and reference version.
2. Open a new local session with a unique ID.
3. Capture audio with explicit timestamps.
4. Apply quality gate.
5. Run engine inference locally.
6. Align recognized output to expected word order.
7. Compute error candidates and supporting evidence.
8. Verify assigned-passage identity and apply calibrated content/sequence thresholds.
9. Emit CORRECT, INCORRECT, CONTENT_MISMATCH, or UNCERTAIN with supporting evidence.
10. Derive task qualification separately from the evaluation outcome and versioned completion policy.
11. Persist result, score/evidence, qualification decision, and policy/model/reference version.

### Output schema (illustrative)

```json
{
  "session_id": "uuid",
  "app_version": "semver",
  "engine": {
    "name": "candidate-engine",
    "version": "verified-version",
    "model_id": "local-model-id"
  },
  "reference": {
    "source_id": "approved-source",
    "version": "reference-version",
    "riwayah": "hafs"
  },
  "target": {
    "surah": 1,
    "from_ayah": 1,
    "to_ayah": 7,
    "word_ids": []
  },
  "decision_policy_version": "policy-version",
  "result": "uncertain",
  "score": null,
  "target_match": null,
  "task_qualified": false,
  "unlock_eligible": false,
  "errors": [],
  "audio_uploaded": false,
  "reward_eligible": false
}
```

An error record should include stable word identity, category, expected token, observed token only when supported, time span, evidence provenance, and calibrated confidence or uncertainty. Raw model outputs should be retained only if needed, consented, and governed by the local data policy.

## 7. Local data model proposal

This is a conceptual schema, not a migration-ready database design.

| Entity | Key fields | Purpose |
|---|---|---|
| quran_reference_version | id, source, version, riwayah, checksum, license | Version and verify canonical reference |
| quran_surah | reference_version_id, surah_no, name metadata | Surah metadata |
| quran_ayah | reference_version_id, surah_no, ayah_no, text, checksum | Ayah reference |
| quran_word | reference_version_id, word_id, surah_no, ayah_no, word_index, text, normalized form | Stable word mapping |
| practice_session | session_id, target, started_at, ended_at, status, app_version | Session lifecycle |
| evaluation_result | session_id, result, engine_version, model_id, policy_version, reference_version_id | Evaluation summary |
| evaluation_error | id, session_id, word_id, error_type, observed_text, time span, evidence | Error localization |
| learner_progress | learner_id/local_profile_id, passage key, progress state, updated_at | Local progress |
| reward_ledger | reward_id, session_id, policy_version, points, created_at | Idempotent rewards |
| model_manifest | model_id, version, checksum, license_id, asset path, capabilities | Local model inventory |

### Database invariants

- Reference identifiers are versioned; do not silently replace text under existing IDs.
- A session pins one reference version and one evaluation-policy version.
- A session is immutable after finalization except for separately logged corrections.
- Reward ledger has a unique constraint on the qualifying session/reward event.
- UNCERTAIN cannot create negative score or penalty.
- Raw audio is not persisted by default; any recording feature requires explicit product, privacy, and retention approval.
- Store timestamps in UTC internally and localize only in presentation.

Database engine (SQLite, Room, SQLDelight, Drift, or other) is **PENDING** until stack audit.

## 8. Greenfield technology selection and bootstrap

Because there is no existing application source code, select the stack before implementation rather than assuming a framework. Evaluate candidate stacks against:
- availability and maturity of on-device AI runtimes/SDKs;
- reliable microphone capture and low-latency streaming integration;
- supported native bridges for candidate Quran engines;
- target platforms and OS/device coverage;
- local database and asset management;
- offline installation/update requirements;
- automated testing, debugging, maintainability, and team capability.

After the Product Owner approves the app framework/runtime and bootstrap approach:
1. Create the application source structure and build configuration.
2. Establish linting, formatting, unit/integration test harness, and CI baseline.
3. Create the minimal app shell and navigation entry point.
4. Add the selected local persistence and asset-management foundation.
5. Add a typed AI-engine adapter boundary without binding product logic to one vendor.
6. Add a demonstrable offline test proving the shell and local assets do not depend on a network service.

Do not prescribe Flutter/Dart, Kotlin, Swift, or another stack until platform and framework selection is approved.

## 9. Offline delivery model

A fully offline first run requires model and reference assets to be present locally before inference. Asset delivery may occur through:
- bundled application assets;
- separately downloaded model packs, only where product accepts a one-time download and then fully local operation;
- managed application-store updates.

**Product interpretation to confirm:** the user's no-cloud requirement clearly forbids cloud inference and audio transmission. Whether initial model installation/update may use a network download is **PENDING**. If “offline” means no network ever, bundle all required assets or provide an approved offline installer.

The runtime must have no hidden cloud fallback.

## 10. Performance and resource management

Measure on representative devices:
- cold model load;
- first partial result latency;
- end-of-passage finalization latency;
- real-time factor;
- peak memory and sustained memory;
- CPU/GPU/NPU utilization;
- battery drain;
- thermal throttling;
- long-session stability;
- background/resume behavior.

Earlier planning mentioned Android 10 / ARM64 / 4 GB RAM as a possible minimum test target and 6–8 GB as a preferred target. These remain **PROPOSED** until product and device validation. Do not treat them as vendor compatibility guarantees.

## 11. Failure handling

| Failure | Expected behavior |
|---|---|
| Model unavailable or checksum mismatch | Block assessment; explain repair/update |
| Unsupported passage/riwayah | Block assessment |
| Microphone permission denied | Offer settings/help; do not start |
| Audio silent/clipped/noisy | Retry or UNCERTAIN |
| Engine timeout/crash | Recover session safely; no false penalty |
| Alignment ambiguity | UNCERTAIN |
| Reference checksum mismatch | Block evaluation |
| Storage unavailable | Do not issue reward until durable persistence succeeds |
| Network unavailable | Local assessment continues after assets installed |



## 12. Distraction App Blocking and Task-Based Unlock Architecture

This subsystem restricts user-selected distracting apps on an adult user's personal Android phone until a Quran task qualifies. Android is the first implementation target; the shared task/qualification/unlock contracts must remain platform-neutral for a later iOS adapter. Enforcement on ordinary Android consumer devices is explicitly best-effort; the first release does not require managed-device provisioning.

### 12.1 Components

- **Focus Policy Repository:** selected app package identifiers/tokens, enabled state, fixed unlock-window duration, target grouping, and policy version. Website targets remain a separate pending scope.
- **Task Qualification Adapter:** accepts an evaluator result plus the versioned task-completion policy; emits TaskQualified only when assigned-passage identity, coverage, and word/sequence criteria pass.
- **Unlock Grant Service:** creates one unique grant per qualified task and starts its 30-minute interval only after platform-confirmed unlock.
- **Unlock Window Ledger:** persists unlock_applied_at, expires_at, grant state, task ID, and selected target set. It never counts active foreground use.
- **Android Target-App Observer:** detects selected target apps becoming foreground through a narrowly scoped, policy-reviewed mechanism.
- **Blocker Surface / Task Router:** displays the restriction and routes the user to the Quran First task Activity when Android permits. It must handle launches from launcher icons and notification taps.
- **Expiry Scheduler/Reconciler:** schedules/reconciles the fixed expiry and reapplies the restriction after deadline, including after process death/reboot.
- **Platform App Blocking Adapter:** translates shared focus policy into Android-native behavior first and a separate iOS-native implementation later.
- **Enforcement Health Monitor:** checks permissions/authorization and reconciles desired lock state with actual platform capability.
- **Local Audit Repository:** stores selected target IDs, task qualification ID, unlock grant, deadline, and enforcement events; it does not collect unrelated app history.

### 12.2 Logical flow

```mermaid
flowchart TD
  Policy[Selected app targets] --> Guard[Android app-blocking adapter]
  Guard --> Locked[Targets restricted]
  Launch[Target launched from icon or notification] --> Observe[Target-app observer]
  Observe --> Block[Blocker surface and task Activity]
  Task[Quran recitation task] --> Eval[Local content and sequence evaluation]
  Eval --> Qualify{Task qualifies?}
  Qualify -->|No match / insufficient evidence| Feedback[Show result; retry or finish without unlock]
  Qualify -->|Match + coverage passes| Choice{Learner retries or finishes?}
  Choice -->|Retry| Feedback
  Choice -->|Finish| Grant[Idempotent unlock grant]
  Grant --> Unlock[Request platform unlock]
  Unlock --> Confirm{Platform confirms unlock?}
  Confirm -->|No| Degraded[ENFORCEMENT_DEGRADED; no timer consumed]
  Confirm -->|Yes| Timer[Start fixed 30-minute elapsed window]
  Timer -->|Before expiry| Timer
  Timer -->|At expires_at| Relock[Reapply target restriction]
  Relock --> Locked
  Health[Permission / service monitor] --> Guard
  Health --> Degraded
```

The diagram represents the desired logical behavior. Android may impose background-Activity launch restrictions or OEM-specific delays; the POC must validate the blocker/route path and provide a safe fallback rather than claiming seamless interception on every device.

### 12.3 States and local data model

Conceptual task states:
- TASK_IN_PROGRESS
- EVALUATED
- CORRECT
- INCORRECT
- CONTENT_MISMATCH
- UNCERTAIN
- RETRY_SELECTED
- FINISH_SELECTED
- TASK_QUALIFIED
- NOT_QUALIFIED

Conceptual focus states:
- LOCKED
- UNLOCK_REQUESTED
- TEMPORARY_ACCESS_ACTIVE
- UNLOCK_WINDOW_EXPIRED
- ENFORCEMENT_DEGRADED

Proposed local entities:

| Entity | Key fields | Purpose |
|---|---|---|
| focus_policy | policy_id, selected_app_targets, unlock_window_ms (default 1,800,000), enabled, version | Defines selected app targets and fixed access window |
| focus_cycle | cycle_id, policy_id, required_task_id, state, created_at, updated_at | Tracks one task-to-access cycle |
| task_evaluation | evaluation_id, task_id, outcome, score, target_match, coverage, sequence_result, policy_version | Stores score/evidence separately from unlock qualification |
| task_qualification | qualification_id, task_id, evaluation_id, learner_action, target_match, coverage_result, qualified, reason, policy_version, created_at | Auditable decision that may create an unlock grant |
| unlock_grant | grant_id, cycle_id, qualification_id, unlock_applied_at, expires_at, state, policy_version | Idempotent proof of temporary access and fixed deadline |
| expiry_schedule | schedule_id, grant_id, platform_schedule_id, expected_deadline, schedule_state | Tracks OS expiry callback/scheduler registration |
| enforcement_event | event_id, target_id, action, result, platform, timestamp, reason, launch_source | Records lock/unlock and launch-routing attempts |
| enforcement_health | required_permissions, last_verified_at, health_state | Shows whether app blocking can operate |

Constraints:
- only a positive task_qualification may create an unlock grant;
- task_qualification requires an explicit FINISH action plus a passing assigned-passage identity and minimum target-coverage/sequence gate;
- an INCORRECT evaluation may still qualify after FINISH when the assigned passage is sufficiently verified and the approved coverage policy passes; score/error feedback remains visible;
- a user FINISH action cannot override CONTENT_MISMATCH, UNCERTAIN, or a failed identity/coverage gate;
- CONTENT_MISMATCH and UNCERTAIN cannot create a grant; RETRY_SELECTED cannot create a grant until a later attempt is finished and passes the gate;
- unique unlock grant per qualification and focus policy/cycle;
- expiry must be exactly the approved window duration after unlock_applied_at;
- a FINISH action alone cannot mutate an unqualified evaluation into a qualified task;
- transitions and deadline persistence must be transactional/idempotent;
- record platform and OS version for diagnostics;
- do not collect/store unrelated app usage if only selected targets are required.

### 12.4 Fixed elapsed-time window and deadline integrity

The confirmed rule is a fixed **30-minute elapsed-time window from successful platform unlock**.

- Start the clock only after the Platform App Blocking Adapter confirms that the selected target set has been unblocked.
- Calculate expires_at = unlock_applied_at + 30 minutes.
- The countdown runs continuously. It does not pause when the user switches apps, locks the screen, idles, or never opens a selected target.
- All selected targets in one grant share one expiry timestamp.
- At expiry, the Expiry Scheduler/Reconciler must reapply the platform restriction.
- Failed or unconfirmed unlock must not start or consume a 30-minute window.
- If unblocking partially fails, do not grant a full-window state to targets whose effective state is unknown; reconcile targets and apply an explicit partial-success policy.
- Persist the absolute expiry and sufficient clock metadata to detect reboot/time anomalies. Use monotonic time for elapsed duration within a boot where available; after reboot, restore from persisted state and run clock-integrity checks.
- A fully offline device has no continuously trusted external time source across reboot. Define safe behavior when clock rollback/tampering is suspected; do not claim perfect anti-tamper timing without independent evidence.

The OS may delay timer delivery. The POC must measure actual relock latency, especially while a target app is foreground and Quran First is not visible.

### 12.5 Platform adapters

**Android personal device — first release**

- User selects the specific apps to restrict and grants the required Usage Access and any additional platform permission used by the chosen implementation.
- UsageStatsManager can read usage events/statistics but does not itself suspend a target package.
- The POC may evaluate a narrowly scoped AccessibilityService or another Play-permitted mechanism for target foreground detection. If AccessibilityService is used, provide prominent in-app disclosure, affirmative consent, and required Play declaration; do not label Quran First an accessibility tool unless it genuinely qualifies.
- Detect launches from both launcher icons and target-app notification taps. Display the blocker surface and route to the Quran First task Activity where allowed.
- Android background-Activity launch rules, OEM variations, battery restrictions, permission revocation, service stop, and alternate launch paths may prevent or delay redirection. Measure these limitations and provide a truthful fallback.
- A normal consumer app cannot call DevicePolicyManager package suspension as a regular install path. Device Owner/Profile Owner provisioning is explicitly not required for the first release.
- Best-effort enforcement is accepted; never promise that a user cannot bypass it.

**iOS personal device — later implementation**

- Keep shared task qualification, fixed-window semantics, and persisted state independent of iOS APIs.
- When iOS work begins, evaluate FamilyControls authorization, FamilyActivityPicker, ManagedSettings shields, and a separate DeviceActivity expiry/reconciliation design.
- Obtain Apple's Family Controls distribution entitlement for the app and relevant extensions before distribution.
- Individual authorization can be revoked. Do not assume the iOS enforcement or timer behavior is identical to Android.

### 12.6 Enforcement reliability and failure behavior

- Persist desired lock state and reconcile it after process restart, boot, permission/authorization changes, and OS updates.
- If permission is revoked or the observer stops, enter ENFORCEMENT_DEGRADED, notify the learner, and do not claim targets remain locked.
- At the fixed deadline, reapply restrictions while the target is foreground where the OS supports it; record actual relock delay.
- Do not count active app usage. The deadline is independent of whether a selected app is opened.
- Initial app blocking is limited to supported selected apps. Website/browser domains, clones, work profiles, and secondary devices remain **PENDING**.
- Quran AI inference and learner audio remain local. App-usage monitoring is a separate sensitive-data domain and must be minimized and disclosed.

### 12.7 Platform references

- [Android UsageStatsManager](https://developer.android.com/reference/android/app/usage/UsageStatsManager)
- [Android AlarmManager exact-alarm guidance](https://developer.android.com/develop/background-work/services/alarms)
- [Google Play exact alarm permission policy](https://support.google.com/googleplay/android-developer/answer/16558241)
- [Android AccessibilityService policy](https://support.google.com/googleplay/android-developer/answer/10964491)
- [Apple Family Controls distribution entitlement](https://developer.apple.com/documentation/familycontrols/requesting-the-family-controls-entitlement)

## 13. Security and privacy architecture

See [05 — Quran Reference, Data & Security](05-quran-reference-data-security.md). Key invariants:
- no audio upload;
- no cloud inference;
- no cloud fallback;
- no raw audio in crash reports/analytics;
- no sensitive content in operational logs;
- network tests must verify the behavior, not merely rely on code inspection.

## 14. Open technical decisions

- Platform order: Android personal devices first, with a later iOS implementation prepared through platform-neutral interfaces (**CONFIRMED**). App framework/runtime and codebase bootstrap: **PENDING**.
- Local DB technology and schema migration tool: **PENDING**.
- Audio sample rate/encoding/channel format: **TO VALIDATE per engine**.
- Native bridge and threading model: **PENDING**.
- Model asset install/update interpretation: **PENDING**.
- Exact confidence calibration and thresholds: **TO VALIDATE**.
- Local audio retention and export policy: **PENDING**.
- Target device matrix: **PENDING**.
