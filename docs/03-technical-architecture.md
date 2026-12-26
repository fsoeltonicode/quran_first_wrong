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
- Application framework, target platforms, and implementation architecture are **PENDING** selection.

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
8. Apply calibrated policy thresholds.
9. Emit CORRECT, INCORRECT, or UNCERTAIN.
10. Persist result and policy/model/reference version.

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

After the Product Owner approves the platform/framework:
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

This subsystem restricts selected distracting apps (for example Instagram) until the learner completes a Quran task. A verified completion grants a fixed 30-minute elapsed-time window after successful platform unlock; at its deadline, the restriction is applied again whether or not the selected apps were used.

### 12.1 Components

- **Focus Policy Repository:** selected app/site tokens or package identifiers, lock policy, fixed unlock-window duration, target grouping, and policy version.
- **Task Completion Adapter:** receives a verified completion event from the Quran learning flow.
- **Unlock Grant Service:** creates one unique grant per completed task and starts its 30-minute period only after successful platform unlock.

- **Unlock Window Ledger:** persists `unlock_applied_at`, `expires_at`, and grant state. It does not count foreground app usage.
- **Expiry Scheduler/Reconciler:** schedules the expiry action and re-applies the platform lock at the deadline; reconciles state after restart/reboot.
- **Platform App Blocking Adapter:** translates focus policy into the platform's supported enforcement controls.
- **Enforcement Health Monitor:** checks required permissions/authorizations and reconciles intended state with platform state.
- **Block Screen / Shield UI:** explains that a target app is restricted and what task unlocks it; UI is not itself the enforcement mechanism.

### 12.2 Logical flow

```mermaid
flowchart TD
  Policy[Selected distraction apps + quota policy] --> Guard[Platform app-blocking adapter]
  Guard --> Locked[Target apps locked]
  Task[Quran task] --> Verify[Task completion verifier]
  Verify --> Grant[Idempotent unlock grant]
  Grant --> Unlock[Temporarily remove restriction]
  Unlock --> Timer[Fixed 30-minute elapsed timer]
  Timer -->|Before expiry| Unlock
  Timer -->|At expires_at| Relock[Reapply platform restriction]
  Relock --> Locked
  Health[Permission / authorization monitor] --> Guard
  Health --> Degraded[ENFORCEMENT_DEGRADED]
```

### 12.3 States and local data model

Conceptual states:
- LOCKED
- TASK_IN_PROGRESS
- UNLOCK_GRANTED
- TEMPORARY_ACCESS_ACTIVE
- QUOTA_EXHAUSTED
- ENFORCEMENT_DEGRADED

Proposed local entities:

| Entity | Key fields | Purpose |
|---|---|---|
| focus_policy | policy_id, selected_targets, unlock_window_ms (default 1,800,000), enabled, version | Defines target set and fixed unlock window |
| focus_cycle | cycle_id, policy_id, required_task_id, state, created_at, updated_at | Tracks one task-to-access cycle |
| unlock_grant | grant_id, cycle_id, task_completion_id, unlock_applied_at, expires_at, state, policy_version | Idempotent proof of temporary access and fixed deadline |
| expiry_schedule | schedule_id, grant_id, platform_alarm_or_activity_id, expected_deadline, schedule_state | Tracks OS expiry callback/scheduler registration |
| enforcement_event | event_id, target_id, action, result, platform, timestamp, reason | Records lock/unlock attempts and outcomes |
| enforcement_health | platform_authorization, required_permissions, last_verified_at, health_state | Shows whether app blocking can operate |

Constraints:
- unique unlock grant per task completion and policy/cycle;
- expiry must be later than unlock_applied_at by exactly the approved window duration;
- the same task completion cannot create multiple overlapping grants unless policy explicitly permits it;
- transitions and deadline persistence must be transactional/idempotent;
- record platform and OS version for diagnostics;
- do not collect/store unrelated app usage if only selected targets are required.

### 12.4 Fixed elapsed-time window and deadline integrity

The confirmed rule is a fixed **30-minute elapsed-time window from successful platform unlock**.

- Start the clock only after the Platform App Blocking Adapter confirms that the selected targets have been unblocked. Task completion alone does not start the clock.
- Calculate `expires_at = unlock_applied_at + 30 minutes`.
- The countdown runs continuously. It does not pause when the user switches apps, locks the screen, idles, or never opens a selected target.
- All selected targets in one grant share one expiry timestamp.
- At expiry, the Expiry Scheduler/Reconciler must reapply the platform restriction.
- If unblocking partially fails, do not silently start a full grant for a target set whose effective state is unknown; reconcile each target and apply an approved partial-success policy.
- Persist both the absolute expiry and enough clock metadata to detect reboot/time anomalies. Use a monotonic clock for elapsed duration during a single boot where available; after reboot, restore from the persisted deadline and run clock-integrity checks.
- A fully offline device has no continuously trusted external time source across reboot. The product must define the safe behavior when clock rollback/tampering is suspected; do not claim perfect anti-tamper timing without an external trusted-time design and measured evidence.

On expiry, timer delivery may be delayed by OS scheduling/background limits. The POC must measure actual relock latency, especially while a target app is foreground and Quran First is not visible.

### 12.5 Platform adapters

**iOS**
- Request FamilyControls authorization for an individual or a family setup as the selected product mode requires.
- Use FamilyActivityPicker for privacy-preserving selection of apps/sites.
- Apply restrictions through ManagedSettings shield settings.
- Candidate approach: register a non-repeating DeviceActivitySchedule whose interval ends at the persisted unlock deadline; use DeviceActivityMonitor interval-end handling to reapply the shield. Apple's docs say interval callbacks are delivered when the device is in use, so test expiry while the target remains foreground, while the device is idle, and on the next device use.
- Do not use a DeviceActivityEvent foreground-usage threshold for this requirement: it measures selected-app activity, whereas this product window expires 30 minutes after unlock regardless of use.
- Confirm schedule registration limits, callback timing, extension execution, and relock latency on physical devices before treating this as reliable.
- Obtain Apple's Family Controls distribution entitlement for the app and relevant extensions before App Store release.
- Individual authorization can be revoked by the device owner; do not claim the control is impossible to bypass.

**Android personal device**
- UsageStatsManager can read usage events/statistics with user-granted Usage Access; it observes usage but does not itself suspend a target package.
- The 30-minute timer is a wall-clock deadline from successful unlock, not a foreground-use counter. Candidate approaches include a timer in the approved blocker component plus AlarmManager deadline reconciliation. Exact alarms require special access for modern targets; SCHEDULE_EXACT_ALARM is user-granted/revocable, while USE_EXACT_ALARM is restricted by Google Play to core alarm/timer/calendar use cases. Do not assume Quran First qualifies for USE_EXACT_ALARM.
- If precise alarm access is unavailable, measure whether the chosen foreground monitor can re-lock while the target remains open; otherwise document a possible relock delay and do not claim exact-time enforcement.
- A POC may evaluate a narrowly scoped AccessibilityService for foreground-app event detection and a blocking surface. This sensitive Play API requires disclosure, affirmative consent, and Play Console declaration; do not set isAccessibilityTool=true unless the app genuinely qualifies as an accessibility tool.
- A normal consumer app cannot use DevicePolicyManager package suspension unless provisioned as Device Owner/Profile Owner or an authorized delegate.
- Treat consumer-device blocking as best-effort until tested. Users may revoke permissions, stop/uninstall the service, or use unsupported bypass routes.

**Android managed-device option**
- DevicePolicyManager setPackagesSuspended can suspend packages at OS level for Device Owner/Profile Owner or an authorized delegate. This is a separate managed-device deployment mode, not the normal consumer app install path.

### 12.6 Enforcement reliability and failure behavior

- Persist desired lock state and reconcile it after process restart, boot, and permission/authorization changes.
- If permission is revoked, move to ENFORCEMENT_DEGRADED and clearly notify the learner; do not claim targets remain locked.
- At the fixed expiry timestamp (unlock_applied_at + 30 minutes), reapply restrictions while the target app is foreground where the OS supports it; measure actual relock delay.
- Do not count active app usage: the deadline is independent of whether a selected app is opened.
- Define whether browser/web versions, clones, profiles, and secondary devices are within supported scope.
- iOS DeviceActivity threshold enforcement must not depend on the main app remaining in the foreground. Android behavior must be proven on every target OS/device tier.
- Quran AI inference and learner audio remain local. App-usage monitoring is a separate sensitive-data domain and must be minimized and disclosed.

### 12.7 Platform references

- [Android UsageStatsManager](https://developer.android.com/reference/android/app/usage/UsageStatsManager)
- [Android AlarmManager exact-alarm guidance](https://developer.android.com/develop/background-work/services/alarms)
- [Google Play exact alarm permission policy](https://support.google.com/googleplay/android-developer/answer/16558241)
- [Android AccessibilityService policy](https://support.google.com/googleplay/android-developer/answer/10964491)
- [Android DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager)
- [Apple FamilyControls AuthorizationCenter](https://developer.apple.com/documentation/familycontrols/authorizationcenter)
- [Apple FamilyActivityPicker](https://developer.apple.com/documentation/familycontrols/familyactivitypicker)
- [Apple ManagedSettings ShieldSettings](https://developer.apple.com/documentation/managedsettings/shieldsettings)
- [Apple DeviceActivitySchedule](https://developer.apple.com/documentation/deviceactivity/deviceactivityschedule)
- [Apple DeviceActivityCenter callback behavior](https://developer.apple.com/documentation/deviceactivity/deviceactivitycenter)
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

- Application framework, target platform(s), and codebase bootstrap: **PENDING**.
- Local DB technology and schema migration tool: **PENDING**.
- Audio sample rate/encoding/channel format: **TO VALIDATE per engine**.
- Native bridge and threading model: **PENDING**.
- Model asset install/update interpretation: **PENDING**.
- Exact confidence calibration and thresholds: **TO VALIDATE**.
- Local audio retention and export policy: **PENDING**.
- Target device matrix: **PENDING**.
