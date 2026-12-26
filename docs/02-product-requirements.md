# 02 — Product Requirements & Feature Specification

- Document ID: QF-PRD-001
- Status: **BASELINE DRAFT — approval required**
- Version: 0.1.0
- Authority: Subordinate to [01 — Master Development Plan](01-master-development-plan.md)

## 1. Purpose and scope

This document describes product behavior and acceptance criteria for the first Quran First baseline. It records known decisions and separates proposed features from confirmed requirements.

The first product slice is offline Quran memorization practice using Hafs 'an 'Asim, with word-sequence correctness as the highest priority. This document does not claim that all listed features are currently implemented.

## 2. Users and roles

| Role | Status | Initial requirements |
|---|---|---|
| Learner | **PROPOSED** | Select passage, recite, view feedback, retry, review local progress |
| Teacher / mentor | **PENDING** | No approved workflow or permissions defined |
| Parent / guardian | **PENDING** | No approved workflow or permissions defined |
| Administrator | **PENDING** | Account and content administration not defined |

The actual target age groups, accessibility needs, and account requirements must be established during product discovery.

## 3. Product constraints

- Riwayah: Hafs 'an 'Asim for initial scope (**CONFIRMED**).
- AI inference and audio processing: entirely on-device/offline (**CONFIRMED**).
- Audio must not be uploaded or sent to a cloud recognition service (**CONFIRMED**).
- Accuracy of memorization and word order is the first AI priority (**CONFIRMED**).
- Do not claim comprehensive tajweed scoring in the first scope unless separately validated (**PROPOSED**).
- If the evidence is inadequate, return an uncertain state and invite retry rather than penalizing the learner (**PROPOSED**).

## 4. Feature inventory

| Feature ID | Feature | Status | Release |
|---|---|---|---|
| F-001 | Select surah/ayah or target passage | **PROPOSED** | POC |
| F-002 | Display approved Hafs reference | **PROPOSED** | POC |
| F-003 | Local microphone capture | **PROPOSED** | POC |
| F-004 | Local audio quality checks | **PROPOSED** | POC |
| F-005 | On-device recitation recognition/alignment | **CONFIRMED constraint / implementation pending** | POC |
| F-006 | Detect missing words (omission) | **PROPOSED** | POC |
| F-007 | Detect substituted words | **PROPOSED** | POC |
| F-008 | Detect additional words (insertion) | **PROPOSED** | POC |
| F-009 | Detect repetition and sequence deviation | **PROPOSED** | POC |
| F-010 | Locate likely error by ayah and word | **PROPOSED** | POC |
| F-011 | CORRECT / INCORRECT / UNCERTAIN result | **PROPOSED** | POC |
| F-012 | Show explanation and retry | **PROPOSED** | POC |
| F-013 | Local practice history and progress | **PROPOSED** | POC / MVP |
| F-014 | Reward/points | **PROPOSED** | MVP |
| F-015 | Full tajweed evaluation | **PENDING / deferred** | Later validation |
| F-016 | Additional riwayat | **PENDING / deferred** | Later |
| F-017 | Cloud account sync | **PENDING** | Not in offline AI scope |
| F-018 | Teacher/guardian dashboards | **PENDING** | Later discovery |
| F-019 | Select distracting apps/websites to restrict | **PROPOSED** | MVP |
| F-020 | Keep selected apps locked until a Quran task is completed | **CONFIRMED product intent / platform implementation pending** | MVP |
| F-021 | Grant a fixed 30-minute unlock window after verified task completion and successful platform unlock | **CONFIRMED** | MVP |
| F-022 | Run the 30-minute countdown continuously and automatically re-lock selected targets at expiry | **CONFIRMED product intent / platform implementation pending** | MVP |
| F-023 | Show enforcement/permission status and recovery guidance | **PROPOSED** | MVP |

## 5. Primary learner workflow

1. Learner opens a memorization practice task.
2. Learner selects or receives a target passage.
3. App loads the approved local reference for the chosen passage.
4. App explains microphone permission and starts local capture only after consent.
5. App checks that audio is usable. Silence, clipping, or excessive noise may result in a retry request.
6. Local AI engine processes the audio.
7. Evaluation aligns recognized words to the target passage.
8. App returns one of the decision states:
   - **CORRECT** — evidence supports a complete, in-scope correct recitation.
   - **INCORRECT** — a specific deviation is sufficiently supported and localized.
   - **UNCERTAIN** — audio or model evidence is insufficient, or systems disagree.
9. App displays the evidence and a suitable next action.
10. App stores the result locally and evaluates reward eligibility.

The evaluation engine must not infer a missing word solely because an audio segment is silent or low quality. Insufficient evidence should be uncertain.

## 6. Error taxonomy

| Error code | Name | Meaning | User feedback |
|---|---|---|---|
| E-OMIT | Omission | Target word appears to be absent | Identify likely omitted word/location |
| E-SUB | Substitution | Recited word differs from target | Identify target and observed candidate when supported |
| E-INS | Insertion | Additional non-target word is detected | Identify inserted segment when supported |
| E-REP | Repetition | Word/sequence repeated unexpectedly | Identify repeated sequence |
| E-SEQ | Sequence deviation | Words or ayat appear in wrong order | Identify earliest reliable divergence |
| E-AUDIO | Audio unusable | Audio quality prevents reliable evaluation | Ask learner to retry |
| E-ALIGN | Alignment uncertain | Recognized words cannot be mapped reliably | Ask learner to retry/review |
| E-OTHER | Other / unresolved | Error does not fit a validated category | Avoid over-specific claims |

Do not label tajweed/pronunciation attributes as memorization errors unless the product owner approves a separate rule set.

## 7. Evaluation result contract

The initial result contract is illustrative and must be refined in the technical design. Confidence must be calibrated against validation data; raw model logits or arbitrary scores must not be presented as calibrated probability.

```json
{
  "session_id": "local-session-id",
  "reference_version": "hafs-reference-version",
  "riwayah": "hafs",
  "target": {
    "surah": 1,
    "from_ayah": 1,
    "to_ayah": 7
  },
  "result": "uncertain",
  "errors": [],
  "reward_eligible": false,
  "audio_uploaded": false
}
```

An error item may contain: stable ayah/word identifier, error type, expected token, observed token if supported, timestamp range, evidence source, and calibrated confidence/uncertainty. Never invent an observed token where the engine does not provide one.

## 8. Decision rules

| State | Meaning | Learner action | Reward |
|---|---|---|---|
| CORRECT | All required target tokens/order satisfy approved policy with sufficient evidence | Continue or finish | Eligible, subject to reward policy |
| INCORRECT | At least one validated error is sufficiently supported | Review highlighted location and retry | Not eligible for that attempt |
| UNCERTAIN | Audio unusable, alignment weak, conflict, or evidence below threshold | Retry / record again | No penalty; no reward |

A correct classification threshold and an incorrect classification threshold must be calibrated independently. The intermediate region maps to UNCERTAIN.

## 9. Reward requirements

**PROPOSED** rules pending Product Owner approval:

- Award only when the attempt is CORRECT and covers the complete assigned target.
- No reward for INCORRECT or UNCERTAIN.
- Uncertain results must not reduce a learner's score, streak, or standing.
- Retry behavior and reward caps must be explicit.
- Reward issuance must be idempotent: replaying the same completed session cannot create duplicate reward.
- Persist the evidence reference and policy version used to calculate eligibility.
- Do not use a reward system to pressure a learner to continue when audio quality or evaluation is uncertain.

Exact point values, streak rules, retry limits, achievements, and anti-abuse policy are **PENDING**.

## 10. Functional acceptance criteria

### Passage selection and reference

- Given a selected passage, the app loads the matching approved Hafs reference version.
- Stable identifiers distinguish surah, ayah, and word.
- UI and evaluator use the same reference version for a session.
- If reference data is unavailable or invalid, evaluation does not start.

### Audio capture and offline

- Microphone access is explicitly permission-gated.
- No audio payload is transmitted to a network endpoint.
- Inference still works in airplane mode after the model and reference assets are installed.
- Audio quality failures lead to a retry/uncertain state rather than a fabricated correction.

### Evaluation

- A supported omission/substitution/insertion/repetition/sequence case is localized to the smallest validated unit.
- The UI differentiates observed evidence from inferred alignment.
- The system does not mark a passage correct when required tokens are missing or unresolved.
- The system emits UNCERTAIN when evidence does not meet calibrated thresholds.
- Every result records model, reference, policy, and app versions.

### Reward and history

- Only approved CORRECT sessions are eligible.
- One session ID can be rewarded at most once.
- UNCERTAIN does not penalize.
- Local history can be read without network access.

## 11. Non-functional requirements

| ID | Requirement | Status |
|---|---|---|
| NFR-01 | AI inference remains on-device | **CONFIRMED** |
| NFR-02 | No audio upload or cloud inference | **CONFIRMED** |
| NFR-03 | Correctness takes priority over speed/model size | **CONFIRMED** |
| NFR-04 | App provides uncertainty rather than unsupported certainty | **PROPOSED** |
| NFR-05 | App reports useful latency, memory, battery, and thermal performance | **PROPOSED** |
| NFR-06 | Local user data can be exported/deleted under a defined policy | **PENDING** |
| NFR-07 | Accessibility and target-device requirements | **PENDING** |
| NFR-08 | Platform-specific app-blocking enforcement reliability must be measured and disclosed | **PROPOSED** |
| NFR-09 | The fixed 30-minute deadline survives process death/reboot; clock-manipulation resistance must be measured and its guarantees documented | **PROPOSED** |
| NFR-10 | App-usage monitoring uses minimum scope, explicit consent, and clear disclosure | **PROPOSED** |
| NFR-11 | Quran audio and AI inference stay local regardless of app-blocking implementation | **CONFIRMED** |



## 12. Distraction App Blocking, Task-Based Unlock, and Usage Quota

This is the intended application lock system: selected distracting apps (for example Instagram) are restricted until the learner completes a Quran task. A verified task completion grants a fixed 30-minute elapsed-time window after the platform successfully unblocks the selected targets. The deadline expires whether or not the user opens any target app.

### Core user journey

1. User selects distracting apps and, where supported, related websites.
2. User enables the platform permissions/authorization needed for app blocking.
3. While the required Quran task is incomplete, selected apps remain LOCKED.
4. The learner completes the task according to approved task rules.
5. Quran First emits one verified TaskCompleted event.
6. The Focus Controller grants a temporary unlock quota.
7. Selected apps become usable while quota remains.
8. Quota is consumed according to the approved usage-counting mode.
9. When quota reaches zero, the platform restriction is reapplied automatically.
10. The next task cycle returns to LOCKED.

### Functional requirements

| ID | Requirement | Acceptance evidence |
|---|---|---|
| AB-01 | User can select target applications/websites | Selection survives restart and uses platform-supported identifiers/tokens |
| AB-02 | Selected targets are blocked before task completion | Launch attempts from supported entry points are restricted |
| AB-03 | Task completion grants temporary access | Only a valid completed-task event generates an unlock grant |
| AB-04 | Unlock allowance is finite and visible | Remaining allowance is persisted and shown to the learner |
| AB-05 | Fixed unlock deadline consumes allowance | Countdown runs continuously from successful unlock, even when selected apps are unused or never opened |
| AB-06 | Quota exhaustion re-locks targets | Restriction returns automatically while target app remains foreground where platform supports it |
| AB-07 | Blocker survives app lifecycle changes | State recovers after process death, reboot, and screen off/on |
| AB-08 | Permission/authorization loss is visible | App reports ENFORCEMENT_DEGRADED and never falsely claims target is locked |
| AB-09 | Repeated task callbacks do not duplicate quota | Idempotent unlock grant per task/session/policy |
| AB-10 | Lock/unlock state is auditable | Local history records target set, task, grant, usage, and relock reason |

### Confirmed 30-minute elapsed-time window

The Product Owner has confirmed that the allowance is **30 minutes from successful unlock**, not 30 minutes of active app usage.

- `unlock_applied_at`: timestamp when the platform successfully removes the restriction for the selected target set.
- `expires_at`: `unlock_applied_at + 30 minutes`.
- The timer continues when Instagram is not opened, when the user switches to another app, when the screen is locked, and while the user is idle.
- The timer does not pause or reset when the selected app is closed/reopened.
- At `expires_at`, the platform restriction must be reapplied.
- If the platform unlock operation fails, no unlock window starts and no 30-minute allowance is consumed.
- A task completion or retry callback may produce at most one unlock grant for the same task/session/policy.
- The selected apps covered by one grant share the same expiry timestamp.

Still **PENDING**: whether distinct target groups may have independent grants; emergency override; daily limits; and exact behavior if the platform reports partial success (some selected apps unblocked, others not).

### Deadline integrity requirements

Persist the grant ID, task-completion ID, target selection, unlock-applied timestamp, expiry timestamp, policy version, platform, and enforcement state. The system must restore the same deadline after app/process termination and device reboot; it must not start a fresh 30-minute timer on restart.

Changing the device clock or time zone must not silently extend the allowance. Because a fully offline app cannot rely on a continuously trusted external clock across reboot, the architecture must document what can be guaranteed locally, detect suspicious clock changes where feasible, and define a safe recovery policy for uncertain time. Do not claim tamper-proof timing until verified.

### Initial state model

LOCKED -> TASK_IN_PROGRESS -> UNLOCK_GRANTED -> TEMPORARY_ACCESS_ACTIVE (30-minute deadline running) -> WINDOW_EXPIRED -> LOCKED.

Any state may enter ENFORCEMENT_DEGRADED if required permission/authorization is revoked or platform enforcement fails. It may return to an active state only after platform authorization is restored and the persisted policy is reconciled.

The app must not display LOCKED as a confirmed state when the OS is no longer enforcing the restriction.

### Platform capabilities and constraints

**iOS**
- Use FamilyControls authorization, including individual authorization for self-directed focus.
- Use FamilyActivityPicker to select apps, categories, and websites.
- Use ManagedSettings to apply OS-managed shields.
- Use a one-off DeviceActivitySchedule/monitor-extension path as a candidate to restore the shield at the fixed expiry time; verify callback timing and target-app foreground behavior in the iOS POC. DeviceActivity is not to be treated as a generic in-process stopwatch.
- Obtain Apple's Family Controls distribution entitlement for the app and relevant Screen Time extensions before App Store release.
- Individual authorization is user-controlled and can be revoked; it is a native system restriction, not an unbreakable lock.

Official references: [AuthorizationCenter](https://developer.apple.com/documentation/familycontrols/authorizationcenter), [FamilyActivityPicker](https://developer.apple.com/documentation/familycontrols/familyactivitypicker), [ManagedSettings ShieldSettings](https://developer.apple.com/documentation/managedsettings/shieldsettings), [DeviceActivitySchedule](https://developer.apple.com/documentation/deviceactivity/deviceactivityschedule), [DeviceActivityCenter](https://developer.apple.com/documentation/deviceactivity/deviceactivitycenter), [Family Controls distribution entitlement](https://developer.apple.com/documentation/familycontrols/requesting-the-family-controls-entitlement).

**Android — personal consumer device**
- UsageStatsManager provides usage events/statistics but does not itself suspend another app.
- A foreground detection/blocking implementation may require additional user-granted access and a narrowly scoped AccessibilityService or another platform-supported mechanism.
- AccessibilityService use must pass current Play policy review, declaration, prominent in-app disclosure, and affirmative user consent. Do not label Quran First an accessibility tool unless its primary purpose genuinely supports people with disabilities.
- Ordinary Play-distributed apps do not have a general permission to suspend arbitrary third-party packages.
- Treat foreground detection and blocker-surface approaches as best-effort until the POC validates real behavior, OEM differences, and bypass routes. Users can revoke permissions or stop/uninstall the service; do not promise an unbypassable hard lock.

Official references: [UsageStatsManager](https://developer.android.com/reference/android/app/usage/UsageStatsManager), [Google Play AccessibilityService policy](https://support.google.com/googleplay/android-developer/answer/10964491), [current Google Play policy](https://support.google.com/googleplay/android-developer/answer/18977446).

**Android — managed-device option**
- DevicePolicyManager setPackagesSuspended can suspend packages at OS level for Device Owner/Profile Owner or an authorized delegate.
- This requires managed-device provisioning and is not the default consumer install-from-Play path.
- Reference: [DevicePolicyManager](https://developer.android.com/reference/android/app/admin/DevicePolicyManager).

### Enforcement reliability tests

The feature is not accepted because a lock icon or overlay appears. Test on every supported OS/device class:
- target app launch while LOCKED is blocked;
- task completion unlocks only the selected target set;
- the 30-minute deadline continues even when target apps are unused or never opened;
- switching to another app does not pause or extend the fixed 30-minute window;
- at quota exhaustion, re-lock happens while target app remains foreground (measure actual delay);
- launch via notification, recents, deep link, browser, and alternate entry point;
- process killed, Quran First force-stopped, device rebooted, screen locked/unlocked;
- system clock/time zone changed;
- blocker permission/authorization revoked;
- low-power/background restrictions and OEM battery management;
- multiple selected apps and rapid switching.

Report enforcement pass rate, missed blocks, missed unlocks, false blocks, quota-accounting error, and relock latency. Define per-platform acceptance thresholds only after POC. A standard Android consumer app must not claim absolute unbypassable blocking.

## 13. Out of scope / not yet specified

- Certified tajweed grading, makharij diagnosis, or teacher replacement.
- Tafsir, translation, and religious guidance content.
- Multi-user classroom workflows.
- Cloud synchronization and account lifecycle.
- Subscription, payment, and monetization.
- Exact UI styling and gamification details.

These require separate requirements and approval.

## 14. Traceability

| Product requirement | Architecture | Test plan |
|---|---|---|
| F-003/F-004 local audio | [03](03-technical-architecture.md) §4 | [06](06-development-testing-release-roadmap.md) §6 |
| F-005–F-010 local recognition/error localization | [03](03-technical-architecture.md) §5 | [04](04-ai-engine-research-benchmark.md) |
| F-002 Quran reference | [05](05-quran-reference-data-security.md) | [06](06-development-testing-release-roadmap.md) §5 |
| F-011/F-012 decision and retry | [03](03-technical-architecture.md) §6 | [06](06-development-testing-release-roadmap.md) §6 |
| F-013/F-014 history and reward | [03](03-technical-architecture.md) §7 | [06](06-development-testing-release-roadmap.md) §7 |
| F-019–F-023 app blocking and task unlock | [03](03-technical-architecture.md) §12 and [05](05-quran-reference-data-security.md) §10 | [06](06-development-testing-release-roadmap.md) §§7–8 |
| NFR-01/NFR-02 offline/privacy | [05](05-quran-reference-data-security.md) | [06](06-development-testing-release-roadmap.md) §8 |


## 15. Open product decisions

- Confirm target user segments and minimum supported device.
- Confirm and approve the MVP feature inventory in this PRD before application implementation begins.
- Confirm account/backend need without violating local inference/audio constraints.
- Approve exact reward policy.
- Decide whether tajweed belongs in a separate later module.
- Approve passage assignment and memorization-review workflows.
