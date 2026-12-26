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
| Adult self-directed learner | **CONFIRMED** | Select passage, recite, view score/feedback, retry or end a session, review local progress, and configure selected-app focus rules |
| Teacher / mentor | **DEFERRED** | No first-release workflow or permissions |
| Parent / guardian | **DEFERRED** | No first-release workflow or permissions; initial audience is adults managing their own devices |
| Administrator | **PENDING** | Account and content administration are not defined |

The initial product is for adults practicing self-discipline on their own personal phones. Minimum supported device/OS tiers and accessibility requirements remain to be validated.

## 3. Product constraints

- Riwayah: Hafs 'an 'Asim for initial scope (**CONFIRMED**).
- AI inference and audio processing: entirely on-device/offline (**CONFIRMED**).
- Audio must not be uploaded or sent to a cloud recognition service (**CONFIRMED**).
- Accuracy of memorization and word order is the first AI priority (**CONFIRMED**).
- Do not claim comprehensive tajweed scoring in the first scope unless separately validated (**PROPOSED**).
- If the evidence is inadequate, return an uncertain state and invite retry rather than penalizing the learner (**PROPOSED**).
- First-release platform and implementation order: **PENDING** Android/iOS feasibility comparison and Product Owner decision.
- Initial app-blocking audience/deployment: adult self-discipline on a personal device; best-effort enforcement is acceptable, and device-owner/MDM provisioning is not required (**CONFIRMED**).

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
| F-011 | CORRECT / INCORRECT / CONTENT_MISMATCH / UNCERTAIN result | **PROPOSED** | POC |
| F-012 | Show explanation and retry | **PROPOSED** | POC |
| F-013 | Local practice history and progress | **PROPOSED** | POC / MVP |
| F-014 | Reward/points | **PROPOSED** | MVP |
| F-015 | Full tajweed evaluation | **PENDING / deferred** | Later validation |
| F-016 | Additional riwayat | **PENDING / deferred** | Later |
| F-017 | Cloud account sync | **PENDING** | Not in offline AI scope |
| F-018 | Teacher/guardian dashboards | **PENDING** | Later discovery |
| F-019 | Select distracting apps to restrict; website/domain scope remains pending | **CONFIRMED app-blocking intent / detailed target scope pending** | MVP |
| F-020 | Keep selected apps restricted until a Quran task is qualified | **CONFIRMED product intent / platform implementation pending** | MVP |
| F-021 | Grant a fixed 30-minute unlock window after verified task completion and successful platform unlock | **CONFIRMED** | MVP |
| F-022 | Run the 30-minute countdown continuously and automatically re-lock selected targets at expiry | **CONFIRMED product intent / platform implementation pending** | MVP |
| F-023 | Show enforcement/permission status and recovery guidance | **PROPOSED** | MVP |
| F-024 | Evaluate selected-app launch interception from launcher icons and notification taps, with blocker/task routing where the selected OS permits | **PROPOSED / platform POC required** | MVP |
| F-025 | Verify assigned passage identity and reject unrelated/off-target content as task completion | **CONFIRMED product correctness requirement / implementation pending** | POC / MVP |

## 5. Primary learner workflow

1. Learner opens a memorization practice task.
2. Learner selects or receives a target passage.
3. App loads the approved local reference for the chosen passage.
4. App explains microphone permission and starts local capture only after consent.
5. App checks that audio is usable. Silence, clipping, or excessive noise may result in a retry request.
6. Local AI engine processes the audio.
7. Evaluation first verifies whether the recited content corresponds to the assigned passage, then aligns recognized words and their order against the approved reference.
8. App returns one of the decision outcomes:
   - **CORRECT** — the assigned passage is sufficiently covered and its required content/order meets the calibrated completion policy.
   - **INCORRECT** — the assigned Quran content is recognized but one or more specific deviations are sufficiently supported and localized; show a score and feedback.
   - **CONTENT_MISMATCH** — the recited content does not match the assigned passage (for example, unrelated speech, a song, or another passage); it is never task-qualified.
   - **UNCERTAIN** — audio quality, alignment, or model evidence is insufficient; do not guess.
9. App displays the score/evidence and offers an appropriate action: retry the assigned passage or finish the session with the current result.
10. Finishing a session after an imperfect but sufficiently verified recitation may qualify the task; the user's choice alone is never sufficient. The assigned-passage match and minimum content-coverage policy must still pass.
11. App stores the result, user action, and separate task-qualification decision locally; reward eligibility is evaluated independently.

The evaluation engine must not infer a missing word solely because an audio segment is silent or low quality. Sound detection alone is not Quran-content verification. Off-target speech/music must not be treated as a successful recitation.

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
| E-MISMATCH | Target-content mismatch | Recited content does not correspond to the assigned passage | Explain mismatch; retry or end without unlock |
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
  "score": null,
  "target_match": null,
  "task_qualified": false,
  "unlock_eligible": false,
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
| INCORRECT | Assigned Quran content is identified, but one or more validated word/sequence errors are sufficiently supported | Review score/highlighted location; retry or finish session | May qualify for unlock only after user chooses to finish AND the separate match/coverage gate passes |
| CONTENT_MISMATCH | Recitation does not match the assigned passage or is unrelated content | Retry with the assigned passage or end session | Not eligible for unlock |
| UNCERTAIN | Audio unusable, alignment weak, conflict, or evidence below threshold | Retry / record again | No penalty; no reward; not eligible for unlock |

A correct classification threshold and an incorrect classification threshold must be calibrated independently. The intermediate region maps to UNCERTAIN.

### Task qualification and session exit

- TASK_QUALIFIED is a separate business decision derived from evaluation evidence, the learner's explicit session choice, and a versioned completion policy; it is not the same field as a screen/button action.
- For both CORRECT and INCORRECT outcomes, the evaluator must first establish that the content corresponds to the assigned passage and passes a minimum target-coverage/identity gate. Word/sequence errors still affect the score and feedback.
- After reviewing the score, the learner may choose **Retry** or **Finish session**. Retry keeps the task open and grants no unlock. Finish may qualify an imperfect (INCORRECT) attempt only when assigned-passage identity and minimum coverage/sequence evidence pass the approved completion policy.
- The Finish action alone must never qualify a task. It cannot waive passage identity or minimum coverage requirements.
- CONTENT_MISMATCH and UNCERTAIN are never task-qualified and never grant an app unlock because the system cannot sufficiently verify that the assigned content was recited.
- If the learner finishes an attempt that fails the match/coverage gate, record it as not qualified/ABANDONED and do not unlock selected apps.
- The exact numeric scoring scale, passage-identity threshold, minimum coverage, and sequence criteria remain **TO VALIDATE** using the frozen AI benchmark and Product Owner approval.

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



## 12. Distraction App Blocking, Task-Based Unlock, and Fixed Access Window

The first release targets adults practicing self-discipline on their own personal devices. The user selects distracting apps to restrict. The first platform (Android or iOS) remains **PENDING**. Best-effort enforcement is accepted and managed-device provisioning is not required. Launcher-icon and notification interception, blocker display, and routing into a Quran First task activity are platform-specific UX candidates that must be proven in the selected-platform POC.

A qualified Quran task may request temporary access. Once the platform confirms that the selected targets are successfully unblocked, a **fixed 30-minute elapsed-time window** starts. This is not an active-use quota: the clock continues even if the user never opens a selected app, switches to another app, locks the screen, or remains idle. At expiry, Quran First attempts to reapply the restriction.

### Core user journey

1. User selects one or more supported app targets and grants the permissions required by the selected platform.
2. Selected targets are restricted while the required Quran task is not qualified.
3. When the user attempts to open a selected target, the platform-specific blocker detects the attempt and displays a restriction/task route where the OS permits.
4. For Android POC, test target launches from launcher icons and notification taps; for iOS POC, test app selection and OS shield behavior.
5. Learner performs the assigned Quran recitation.
6. The local AI evaluator verifies target-passage identity, word content/order, coverage, and evidence quality; it generates a score and outcome.
7. Learner reviews the score and may retry or finish the session. Finishing is a user choice, not an automatic qualification.
8. A separate task-to-unlock policy decides whether the evaluated result qualifies. The exact policy—including treatment of imperfect-but-matched recitation and whether Finish is required—remains **PENDING**.
9. Only a task accepted by the approved policy emits one idempotent TaskQualified event.
10. The Focus Controller requests platform unlock. The 30-minute clock starts only after platform confirmation of successful unlock.
11. At the fixed deadline, the Focus Controller reapplies the restriction and returns to LOCKED.

### Task qualification rules

The system must verify **what was recited**, not merely that sound was detected.

- The assigned Quran passage must be identified with sufficient evidence.
- Required word coverage and order must satisfy the approved, calibrated completion policy.
- Unrelated speech, songs, silence, or a different passage must produce CONTENT_MISMATCH or UNCERTAIN, never a qualified task.
- CONTENT_MISMATCH and UNCERTAIN cannot unlock selected apps.
- **PENDING policy decision:** determine whether INCORRECT attempts can qualify when the assigned passage is clearly identified and minimum coverage/sequence requirements pass, and whether the learner must explicitly choose Finish. Candidate policies must be benchmarked and reviewed. Regardless of policy, CONTENT_MISMATCH and UNCERTAIN must not be treated as verified task completion.
- The UI may display a score and explain errors even when the task is not qualified. The user cannot override the evaluator by pressing an end/finish button.
- Exact score scale, passage-identity threshold, minimum coverage, and acceptance threshold for passages with errors remain **TO VALIDATE** through benchmark and Product Owner approval.

### Functional requirements

| ID | Requirement | Acceptance evidence |
|---|---|---|
| AB-01 | User can select app targets | Selection survives restart and uses platform-supported identifiers/tokens |
| AB-02 | Selected targets are restricted until a task qualifies | Launch attempts from supported entry points show the blocker / task route where the OS permits |
| AB-03 | Only a task accepted by the approved task-to-unlock policy requests unlock | Decision table for CORRECT/INCORRECT/CONTENT_MISMATCH/UNCERTAIN is explicitly approved and tested; mismatched or unverifiable content cannot qualify |
| AB-04 | Unlock deadline is visible | Persisted expiry timestamp/countdown is shown; no foreground-use counter is used |
| AB-05 | Fixed deadline runs continuously | Countdown runs from successful platform unlock, even when target apps are unused or never opened |
| AB-06 | Expiry re-locks targets | Restriction is reapplied automatically; measure latency while target remains foreground where supported |
| AB-07 | Blocker state survives lifecycle changes | State is reconciled after process death, reboot, and screen off/on |
| AB-08 | Permission/authorization loss is visible | App reports ENFORCEMENT_DEGRADED and never falsely claims target is locked |
| AB-09 | Task callbacks are idempotent | One unlock grant at most per task/session/policy |
| AB-10 | Lock/unlock state is auditable | Local history records target set, qualified task ID, grant, expiry, and relock result |
| AB-11 | Launcher and notification entry paths are covered | POC and acceptance tests cover opening a target from its icon and tapping its notification |

### Confirmed 30-minute elapsed-time window

- unlock_applied_at: timestamp when the platform confirms successful removal of the restriction for the selected target set.
- expires_at: unlock_applied_at + 30 minutes.
- The timer continues when the selected app is not opened, when the user switches apps, when the screen is locked, and while the user is idle.
- The timer does not pause or reset when the selected app is closed/reopened.
- At expires_at, the platform restriction must be reapplied.
- If the platform unlock operation fails, no unlock window starts and no 30-minute interval is consumed.
- Targets in one grant share the same expiry timestamp. Independent target-group windows and partial-success handling remain **PENDING**.

### Deadline integrity requirements

Persist grant ID, qualified-task ID, target selection, unlock-applied timestamp, expiry timestamp, policy version, platform, OS version, and enforcement state. Restore the same deadline after process termination/reboot; never start a fresh 30-minute interval merely because the app restarted.

A fully offline device has no continuously trusted external time source across reboot. Detect suspicious clock changes where feasible and define a safe recovery policy; do not claim tamper-proof timing until independently validated.

### Initial state model

LOCKED -> TASK_IN_PROGRESS -> EVALUATED -> (CORRECT | INCORRECT | CONTENT_MISMATCH | UNCERTAIN) -> (RETRY | FINISH) -> TASK_QUALIFIED or NOT_QUALIFIED.

Only a task accepted by the approved task-to-unlock policy may produce TASK_QUALIFIED and proceed to UNLOCK_REQUESTED -> TEMPORARY_ACCESS_ACTIVE -> UNLOCK_WINDOW_EXPIRED -> LOCKED. The policy must reject CONTENT_MISMATCH and UNCERTAIN; treatment of imperfect matched recitations and explicit Finish action remains pending.

Any enforcement state may enter ENFORCEMENT_DEGRADED if a required permission is revoked, the service stops, or platform enforcement fails. The UI must never display confirmed LOCKED when the OS is no longer enforcing the restriction.

### Platform capabilities and constraints

**Android personal device — candidate for first release (not yet selected)**

- The release is for ordinary adult-owned personal devices; device-owner/profile-owner, MDM, or enterprise provisioning is not required.
- UsageStatsManager can expose usage events/statistics but does not itself suspend another app.
- The POC may evaluate a narrowly scoped AccessibilityService or another platform-permitted mechanism to detect the selected target becoming foreground, including launches from the launcher and notification taps.
- The intended user experience is to display a blocker surface and route into the Quran First task Activity. Android background-activity launch restrictions and OEM behavior may prevent a seamless redirect; the POC must record launch delay, target-app flash, and fallback behavior.
- If AccessibilityService is used, it must pass current Play policy review, declaration, prominent in-app disclosure, and affirmative consent. Do not misrepresent Quran First as an accessibility tool.
- Best-effort enforcement is accepted. Users may revoke permissions, stop/uninstall the service, or use unsupported bypass routes. Do not promise an unbypassable hard lock.

Official references: [UsageStatsManager](https://developer.android.com/reference/android/app/usage/UsageStatsManager), [Google Play AccessibilityService policy](https://support.google.com/googleplay/android-developer/answer/10964491), [current Google Play policy](https://support.google.com/googleplay/android-developer/answer/18977446).

**iOS personal device — candidate platform (release order not yet selected)**

- Prepare a platform-specific adapter boundary; do not couple shared task/qualification logic to Android APIs.
- When iOS work begins, evaluate FamilyControls authorization, FamilyActivityPicker, ManagedSettings shields, and a DeviceActivity deadline path.
- Distribution requires Apple's Family Controls entitlement approval for the app and relevant Screen Time extensions; individual authorization can be revoked.
- iOS implementation and timing guarantees are not part of the first release.

### Enforcement reliability tests

Test on the selected platform's supported OS/device matrix. If Android is selected, include:
- opening a selected target from its launcher icon while LOCKED;
- tapping a selected target's notification while LOCKED;
- blocker visibility, route into Quran First task activity, target-app flicker, and launch-to-block latency;
- task-to-unlock policy outcomes for CORRECT, INCORRECT, CONTENT_MISMATCH, and UNCERTAIN;
- unlock only after successful platform confirmation;
- the 30-minute deadline continues even when no target app is opened;
- expiry re-lock while target remains foreground where OS allows;
- process death, force-stop, reboot, screen lock/unlock, clock/time-zone changes;
- permission revocation, service stop, OEM battery/background restrictions, and alternate launch paths.

Report enforcement pass rate, missed blocks, missed unlocks, false blocks, permission-health failures, and relock latency. Set acceptance thresholds only after POC. Best-effort consumer Android blocking must not be described as absolute or unbypassable.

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
| F-011/F-012 decision and retry | [03](03-technical-architecture.md) §6 | [04](04-ai-engine-research-benchmark.md) §§5–8 and [06](06-development-testing-release-roadmap.md) §6 |
| F-013/F-014 history and reward | [03](03-technical-architecture.md) §7 | [06](06-development-testing-release-roadmap.md) §7 |
| F-019–F-023 app blocking and task unlock | [03](03-technical-architecture.md) §12 and [05](05-quran-reference-data-security.md) §10 | [06](06-development-testing-release-roadmap.md) §§7–8 |
| NFR-01/NFR-02 offline/privacy | [05](05-quran-reference-data-security.md) | [06](06-development-testing-release-roadmap.md) §8 |


## 15. Open product decisions

- Confirm the minimum supported Android version, OEM/device matrix, and app-target scope.
- Confirm and approve the MVP feature inventory in this PRD before application implementation begins.
- Confirm account/backend need without violating local inference/audio constraints.
- Approve exact reward policy.
- Decide whether tajweed belongs in a separate later module.
- Approve passage assignment and memorization-review workflows.
