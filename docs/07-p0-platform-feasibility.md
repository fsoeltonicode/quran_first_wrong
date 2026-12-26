# 07 — P0 Platform and Blocker Feasibility Assessment

- Document ID: QF-P0-PLAT-001
- Status: **PRELIMINARY RESEARCH — platform decision pending**
- Version: 0.1.0
- Assessment date: 2026-12-26
- Authority: Subordinate to [01 — Master Development Plan](01-master-development-plan.md)

## 1. Purpose

Record the initial platform feasibility assessment for Quran First before selecting the first implementation platform or application framework. This assessment is a decision aid, not evidence that an app-blocking proof of concept has passed.

The first-release platform remains **PENDING**. Android and iOS are both candidates. The decision must account for app-blocking reliability on a personal device, fixed 30-minute elapsed-time expiry, offline AI integration, distribution requirements, target-user device coverage, and long-term maintenance.

## 2. Product constraints already confirmed

| Constraint | Status |
|---|---|
| Initial audience is adults seeking personal self-discipline | **CONFIRMED** |
| Users manage their own personal devices | **CONFIRMED** |
| Device Owner/Profile Owner, MDM, and enterprise provisioning are not required | **CONFIRMED** |
| Best-effort enforcement is acceptable; do not promise an unbypassable lock | **CONFIRMED** |
| AI inference and audio processing are local; no audio upload or cloud inference | **CONFIRMED** |
| Initial recitation scope is Hafs 'an 'Asim; memorization and word sequence are the priority | **CONFIRMED** |
| Successful platform unlock starts a fixed 30-minute elapsed-time window, whether or not a target app is used | **CONFIRMED** |
| First platform (Android or iOS) | **PENDING** |
| Exact task-to-unlock policy, including imperfect-but-matched recitation and any explicit Finish action | **PENDING** |

A separate task-to-unlock policy must be approved. At minimum, unrelated speech/music, a different passage, and evidence that is too uncertain must not be mistaken for completion of the assigned Quran task.

## 3. Platform comparison

### 3.1 Android personal device

**Potential implementation path**

- Use the narrowest practical app-target selection and observation approach.
- Android's UsageStatsManager exposes usage history/statistics and event queries. Most methods require the user to grant Usage Access from system settings; it is not an OS package-suspension API. See the [UsageStatsManager reference](https://developer.android.com/reference/android/app/usage/UsageStatsManager).
- If a foreground observer or blocker relies on AccessibilityService, the app must follow current Google Play declarations and prominent in-app disclosure/affirmative-consent requirements. Quran First must not claim to be an accessibility tool unless its primary purpose genuinely serves people with disabilities. Automation use must be narrow and clearly understood. See [Google Play's AccessibilityService policy](https://support.google.com/googleplay/android-developer/answer/10964491).
- Android restricts starting Activities from the background to prevent disruptive UI. User actions such as launching an app from the launcher or tapping a system notification have defined exceptions, but an app that detects another app becoming foreground cannot assume it can always force a new blocker Activity to the foreground. See [Android Activity security and background-start restrictions](https://developer.android.com/guide/components/activities/secure-bal).
- DevicePolicyManager package suspension is not a normal consumer-device path; it requires Device Owner/Profile Owner or an authorized delegate. This is not part of the current product direction.
- Exact alarms require special handling. Android documents that SCHEDULE_EXACT_ALARM is not pre-granted to most fresh installs targeting API 33+ on Android 14+; the user may need to grant it, and the app must gracefully degrade if unavailable. USE_EXACT_ALARM is limited to qualifying alarm/calendar use cases. See [Android 14 exact-alarm behavior](https://developer.android.com/about/versions/14/changes/schedule-exact-alarms) and [AlarmManager guidance](https://developer.android.com/develop/background-work/services/alarms).

**Initial assessment**

Android can support a best-effort consumer implementation, consistent with the confirmed enforcement tolerance. The main risks are timely detection, reliable presentation of the blocker after a third-party app launch, Play policy constraints if AccessibilityService is required, OEM/background-service variation, permission revocation, and exact re-lock timing. A visible overlay by itself is not proof of effective blocking.

### 3.2 iOS personal device

**Potential implementation path**

- FamilyControls supports individual authorization by the device owner; the framework presents a system authorization flow. See [Family Controls](https://developer.apple.com/documentation/familycontrols) and [AuthorizationCenter](https://developer.apple.com/documentation/familycontrols/authorizationcenter).
- FamilyActivityPicker allows the user to select applications, categories, and web domains. The app receives privacy-preserving opaque tokens rather than ordinary app names/identifiers. Tokens are invalidated if authorization is revoked. See [FamilyActivityPicker](https://developer.apple.com/documentation/familycontrols/familyactivitypicker) and [FamilyActivitySelection](https://developer.apple.com/documentation/familycontrols/familyactivityselection).
- ManagedSettings can apply OS-managed shields to selected apps. DeviceActivity provides system-managed monitoring and extension callbacks. See [DeviceActivityMonitor](https://developer.apple.com/documentation/deviceactivity/deviceactivitymonitor).
- Distribution requires Apple approval of the Family Controls entitlement for the app and applicable Screen Time extensions. This is a release dependency, not a guaranteed approval. See [Requesting the Family Controls entitlement](https://developer.apple.com/documentation/familycontrols/requesting-the-family-controls-entitlement).
- DeviceActivitySchedule is calendar-based. Apple's documentation for intervalDidEnd states that the callback is invoked when the device is in use outside the scheduled interval (or monitoring is stopped during an interval). Therefore the callback must not be assumed to behave like a generic, exact in-process stopwatch. Test idle, screen-locked, and target-foreground cases on physical devices. See [DeviceActivitySchedule](https://developer.apple.com/documentation/deviceactivity/deviceactivityschedule) and [intervalDidEnd](https://developer.apple.com/documentation/deviceactivity/deviceactivitymonitor/intervaldidend%28for%3A%29).

**Initial assessment**

iOS offers a more direct OS-managed shield and privacy-preserving app picker for individual self-control. Its main gates are Family Controls entitlement approval and proof that the 30-minute expiry/re-shield behavior satisfies the product requirement in real device states. The system shield path is promising, but exact timing must be demonstrated rather than assumed.

## 4. Preliminary comparison matrix

| Dimension | Android personal device | iOS personal device |
|---|---|---|
| App selection | Requires a carefully scoped selection/visibility design; broad installed-app inventory may trigger additional Play scrutiny | Native FamilyActivityPicker for apps, categories, and web domains using opaque tokens |
| Blocking primitive | Best-effort observer/blocker path; no general consumer API to suspend arbitrary third-party apps | ManagedSettings OS shield |
| Route user to Quran First task | Background Activity Launch restrictions may limit automatic redirection after a third-party launch | OS shield can present a configured system-managed restriction experience; custom action/routing needs POC |
| Permission/authorization | Usage Access and possibly AccessibilityService; user can revoke or stop the service | Individual Family Controls authorization; tokens become invalid if authorization is revoked |
| Store/distribution gate | AccessibilityService declaration, disclosure, affirmative consent, and policy review if used | Family Controls distribution entitlement approval for app and relevant extensions |
| Fixed 30-minute expiry | Exact alarm access may be denied by default for many new installs; fallback scheduling can introduce delay | DeviceActivity schedule and extension callbacks; interval-end callback behavior must be measured, especially for idle/locked states |
| Managed-device requirement | Not required for best-effort consumer path; stronger package suspension would require managed-device ownership | Individual authorization is supported; no MDM requirement for the intended self-control mode |
| Preliminary strength | **Best-effort; higher implementation and policy uncertainty** | **Stronger native shield path; entitlement and expiry-callback validation required** |

This matrix is directional. It does not rank either platform as the final choice. Test results, target-user device distribution, and Product Owner preference still matter.

## 5. P0 proof-of-concept plan

Run small, disposable blocker prototypes before committing to the production app framework. Do not build the entire product around an unproven app-blocking mechanism.

### Android POC

1. Select one target app with the narrowest permitted selection mechanism.
2. Verify whether Usage Access can detect the target becoming foreground across supported Android versions and OEMs.
3. Test opening the target from its launcher icon and tapping one of its notifications.
4. Measure detection delay, whether the target briefly appears, whether Quran First can present its blocker/task Activity, and what fallback is possible when background launch is restricted.
5. If AccessibilityService is evaluated, test the exact proposed behavior against the current Play declaration, in-app disclosure, affirmative-consent, and narrow-purpose requirements.
6. Test 30-minute elapsed expiry with the target never opened, target continuously foreground, screen locked, app process terminated, device rebooted, exact-alarm access granted/denied, and permissions revoked.
7. Record enforcement pass rate, missed blocks, false blocks, expiry/re-lock delay, battery impact, and bypass paths.

### iOS POC

1. Request individual Family Controls authorization on a personal test device.
2. Use FamilyActivityPicker to select one test app and apply a ManagedSettings shield.
3. Verify shield behavior at launch and the available user action to return to Quran First.
4. Register a non-repeating DeviceActivity schedule for the fixed expiry deadline and reapply the shield through the relevant extension callback.
5. Test expiry with the device active, target app foreground, screen locked/idle, app process not running, device restart, and authorization revoked.
6. Measure actual callback/re-shield delay and confirm entitlement requirements for the app and extensions.
7. Record shield reliability, missed re-shields, callback delay, authorization recovery, and distribution blockers.

### Shared timer acceptance tests

For either candidate platform, verify:

- The clock starts only after platform-confirmed successful unlock.
- The expiry is exactly the recorded start plus 30 minutes.
- The deadline continues while target apps are unused, the user switches apps, or the screen is locked.
- A failed unlock does not consume the 30-minute window.
- App/process restart does not create a fresh 30-minute window.
- Actual re-lock delay is measured rather than assumed.
- Permission/authorization loss enters ENFORCEMENT_DEGRADED and is visible to the user.

## 6. Task-to-unlock policy remains a separate P0 decision

Do not couple task qualification to a particular AI engine or platform adapter. Define the business rule independently and benchmark it.

Candidate policies to compare:

- **Strict:** only a sufficiently verified CORRECT result qualifies.
- **Matched-but-imperfect:** an INCORRECT result may qualify only if the assigned passage is positively identified and an approved minimum coverage/sequence gate passes; decide whether the user must explicitly choose Finish.
- **Other policy:** only if the Product Owner explicitly defines and approves it.

Every policy must reject unrelated speech/music, a different passage, and evidence that is too uncertain to establish the assigned task. Compare task-qualification precision, false accepts on off-target examples, and learner retry/finish experience. No policy is selected by this document.

## 7. P0 exit gate

P0 is complete only when:

1. The Product Owner selects Android or iOS as the first release platform (or explicitly approves a staged dual-platform plan).
2. The selected platform has a reproducible blocker POC on representative personal devices.
3. Launcher/notification or OS-shield behavior is measured and documented for the selected platform.
4. The fixed 30-minute elapsed window and actual re-lock behavior pass agreed tests, including idle/locked and target-foreground conditions.
5. The task-to-unlock policy is approved, including imperfect-but-matched recitations and any explicit Finish behavior.
6. Minimum OS versions, device tiers, permission model, and distribution/store gates are documented.
7. The app framework/runtime is selected only after local AI integration and native app-blocking feasibility are both considered.

Until these gates pass, keep platform order, task qualification policy, and app framework marked **PENDING**. Quran First remains a greenfield documentation project; this report does not imply that a prototype or production feature exists.

## 8. Official source register

- Android UsageStatsManager: https://developer.android.com/reference/android/app/usage/UsageStatsManager
- Android background Activity launch restrictions: https://developer.android.com/guide/components/activities/secure-bal
- Android exact alarms: https://developer.android.com/about/versions/14/changes/schedule-exact-alarms
- Android AlarmManager: https://developer.android.com/develop/background-work/services/alarms
- Google Play AccessibilityService policy: https://support.google.com/googleplay/android-developer/answer/10964491
- Apple Family Controls: https://developer.apple.com/documentation/familycontrols
- Apple FamilyActivityPicker: https://developer.apple.com/documentation/familycontrols/familyactivitypicker
- Apple FamilyActivitySelection: https://developer.apple.com/documentation/familycontrols/familyactivityselection
- Apple DeviceActivitySchedule: https://developer.apple.com/documentation/deviceactivity/deviceactivityschedule
- Apple intervalDidEnd: https://developer.apple.com/documentation/deviceactivity/deviceactivitymonitor/intervaldidend%28for%3A%29
- Apple Family Controls entitlement: https://developer.apple.com/documentation/familycontrols/requesting-the-family-controls-entitlement
