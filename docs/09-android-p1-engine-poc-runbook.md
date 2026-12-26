# 09 — Android P1 Engine POC Runbook

- Document ID: QF-P1-ANDROID-POC-001
- Status: **READY FOR DEVICE EXECUTION — device identity and test evidence pending**
- Version: 0.1.0
- Created: 2026-12-26
- Authority: Subordinate to [01 — Master Development Plan](01-master-development-plan.md), [07 — P0 Platform and Blocker Feasibility](07-p0-platform-feasibility.md), and [08 — P1 AI Engine and License Audit](08-p1-ai-engine-license-audit.md)

## 1. Purpose and boundary

The Product Owner has confirmed that an Android device is available for P1 testing. This runbook defines a controlled Android validation track for the Quran First AI candidates.

**Important boundary:** Android availability is a test-environment fact, not a final platform decision. P0 still compares Android and iOS before the Product Owner selects the first-release platform.

This POC is an isolated engineering harness, not the production Quran First application. It must not implement app blocking, rewards, accounts, cloud services, analytics, or product UI. Its only purpose is to establish whether candidate AI engines can be installed, initialized, run offline, and evaluated against the same Hafs recordings on a real Android device.

## 2. Device facts to record before testing

Capture the following once for every physical test device:

| Field | Required evidence |
|---|---|
| Manufacturer and model | Android Settings > About phone; record exact model code if visible |
| Android version | Full version/build number |
| API level | adb shell getprop ro.build.version.sdk |
| Build fingerprint | adb shell getprop ro.build.fingerprint |
| Primary ABI | adb shell getprop ro.product.cpu.abi |
| Supported ABIs | adb shell getprop ro.product.cpu.abilist |
| RAM | Device specification and runtime memory observation |
| Free storage | Available internal storage before and after model installation |
| Battery / power mode | Battery percentage, saver state, thermal status |
| Microphone route | Built-in microphone; record headset/Bluetooth only as a separate test |
| Network state | Wi-Fi/mobile state during install and during airplane-mode test |

Use these read-only ADB commands to collect the technical fields:

\`\`\`bash
adb devices
adb shell getprop ro.product.manufacturer
adb shell getprop ro.product.model
adb shell getprop ro.build.version.release
adb shell getprop ro.build.version.sdk
adb shell getprop ro.build.fingerprint
adb shell getprop ro.product.cpu.abi
adb shell getprop ro.product.cpu.abilist
adb shell cat /proc/meminfo
\`\`\`

Do not include IMEI, phone number, serial number, account identifiers, personal audio, or unrelated app-use data in the report.

## 3. Candidate package lanes — keep them separate

Do not place the two engines in one test flavor until dependency/runtime compatibility has been proven. Build separate app variants so a native dependency or ONNX runtime collision cannot contaminate results.

### 3.1 Tilawa v6

- Upstream source and native Android documentation currently describe v6 / @tilawa/core 3.0.0.
- The Android SDK documentation marks native SDK support experimental.
- The current Maven Central details page still exposes dev.tilawa:tilawa-android:2.5.1, not the documented v6 3.0.0 artifact.
- The published 2.5.1 artifact must **not** be treated as proof that v6 is available through Maven. Upstream NOTICE says core 3.0.x ships the new v6 stack and removes legacy 1.x/2.x assets.

POC steps:
1. First attempt dependency resolution for the upstream-documented v6 coordinate only in a disposable Gradle branch. Record whether Gradle resolves it, the repository metadata, and the resolved AAR checksum.
2. If it does not resolve, do not silently fall back to 2.5.1. Follow the upstream native-build instructions from a pinned source commit/tag and publish the locally built AAR only into a temporary local Maven repository.
3. Record the exact Tilawa Git commit, @tilawa/core version, native wrapper revision, model IDs/versions, reference version, and SHA-256 checksums.
4. At initialization, explicitly set telemetry = false.
5. Do not integrate startRecording, error-report generation, or any upload/report endpoint.
6. Inspect the manifest and runtime requests. Identify first-run model/reference retrieval and verify local cache behavior.

### 3.2 Golden Quran Tasmee Engine

Keep published-artifact and source-build lanes separate:

- Current Sonatype details page exposes org.goldenquran:tasmee-engine:0.4.9 as the Android AAR.
- Current source repository build configuration says 0.7.0.
- The PyPI page currently shows a 0.6.0 Python distribution; it is a different package channel and does not establish the Android AAR version.

POC steps:
1. Use Maven 0.4.9 as the currently visible published Android-AAR baseline; verify the artifact resolves in a clean Gradle build.
2. In a separate source-build lane, pin a specific upstream Git commit/tag and build the Android library from source (do not use an unpinned default branch).
3. Record the Maven AAR checksum or source commit/build checksum, model version, token/span-table version, and asset checksums.
4. Verify the model is packaged locally and stored uncompressed where the upstream packaging instructions require androidResources noCompress += "tsm".
5. Inspect the merged manifest and dependency tree; the expected engine permission includes microphone access.
6. Capture network traffic during initialize/listen/inference; no network use must be demonstrated rather than assumed.

### 3.3 Pinning rule

No moving main/latest, dynamic Gradle versions, or floating dependency ranges in a test record. For each run, store:
- exact group/artifact/version or source commit SHA;
- source tag and build toolchain;
- Android Gradle Plugin, Gradle wrapper, Kotlin, NDK and JDK versions;
- model/reference/data asset versions and SHA-256 checksums;
- APK SHA-256 and build variant;
- dependency lockfile or Gradle dependency report.

## 4. Minimal harness behavior

Each engine-specific variant must expose only:

1. **Environment page:** app version, engine version, model/reference version, device facts, initialization status.
2. **Asset check:** whether model and Quran reference files exist locally; expected size and checksum result.
3. **Microphone permission:** explain the purpose and request only when the user starts a recitation test.
4. **Passage setup:** use the identical assigned Hafs surah/ayah range in both candidates.
5. **Live assessment:** display engine-native events without inventing or normalizing error labels not provided by evidence.
6. **Final result export:** export a local JSON result manifest and metrics; do not export audio by default.
7. **Network/privacy status:** record airplane-mode state and any observed outbound traffic.

The harness must not include a cloud fallback, online speech recognition, analytics SDK, crash-upload service, or automatic audio reporting.

## 5. Common test corpus and procedure

Use the same audio files, target passage, sample rate policy, and ground-truth annotations for both engines. Freeze the corpus and publish its manifest before comparing results.

Minimum POC challenge set:

| Case | Expected behavior |
|---|---|
| Correct assigned passage | Do not report unsupported errors |
| Omitted word | Detect/localize only when evidence is sufficient |
| Substituted word | Detect/localize expected and observed word where supported |
| Inserted word | Detect only with sufficient sequence evidence |
| Repeated word/ayah | Apply the engine's documented repetition handling; do not assume repetition is always an error |
| Sequence deviation | Identify earliest reliable divergence |
| Similar-ayah substitution | Verify target-passage identity, not only local word match |
| Wrong Quran passage | Must not be accepted as the assigned task |
| Unrelated speech | Must not be accepted as Quran task completion |
| Music/song | Must not be accepted as Quran task completion |
| Silence / non-speech | Return unusable/uncertain behavior |
| Noise / clipping / low volume | Return uncertain/retry behavior when evidence is insufficient |
| Pause / breath / restart | Preserve the engine's documented session behavior |

The POC does not approve a production task-to-unlock policy. It only establishes the raw evidence and failure modes required for the later policy decision. CONTENT_MISMATCH and UNCERTAIN must remain distinct from valid completion.

## 6. Offline and privacy test protocol

Run the phases in order and retain timestamped logs:

### A. First install / asset provisioning
- Install the test APK while connected to the network.
- Record every network destination, DNS lookup, HTTP(S) request, downloaded asset, and byte count.
- Hash model and reference assets after download.
- Verify that model/reference provisioning can be completed before the recitation session begins.
- Document whether the candidate needs a first-run network connection.

### B. Offline inference
- Enable airplane mode and verify Wi-Fi and mobile data remain off.
- Force-stop and relaunch the test app.
- Initialize the engine and run the frozen sample set.
- Repeat after device restart.
- Confirm no model/reference re-download is required.
- Capture outbound traffic using an appropriate local test method; unexplained egress is a P1 blocker.
- Verify no audio, transcript, target passage, Quran positions, or assessment result is transmitted.

### C. Privacy configuration
- Tilawa: telemetry explicitly disabled; no opt-in recording/report APIs called.
- Tasmee: verify no unapproved network code or unexpected permissions in the resolved artifact.
- Both: no cloud inference, audio upload, ad SDK, analytics, or remote error-report path.

Airplane-mode success alone does not prove absence of network egress under all conditions. Keep packet-capture evidence and app logs.

## 7. Performance measurements

For each engine and each device, report:
- model/reference cold initialization time;
- warm initialization time;
- time to first event;
- total assessment time and real-time factor;
- peak app process RAM / PSS;
- APK and installed data size;
- CPU utilization;
- battery change across a standardized test block;
- Android thermal status before/after;
- crashes, ANRs, native errors, and memory pressure;
- result latency and word-localization coverage.

Run at least:
- 10 cold starts;
- 10 warm starts;
- 20 clean recitation sessions;
- 20 planted-error sessions spanning at least omission, substitution, insertion, repetition and sequence deviation;
- the complete off-target set (wrong passage, unrelated speech/music and silence).

This is a POC-sized smoke run, not a statistically sufficient production benchmark. A larger reciter-independent benchmark remains a later phase.

## 8. Acceptance and blocking conditions

A candidate is not P1-ready when any of these occur:
- only a cloud/service path works;
- the inference path uploads audio or recognized content;
- telemetry cannot be disabled or explained and approved;
- model/reference checksum is unknown or does not match the manifest;
- the actual artifact cannot be tied to a reproducible source/version;
- wrong passage, unrelated speech/music or silence can qualify as task completion;
- uncertainty is forced into correct/incorrect without evidence;
- the package fails on the declared ABI/API level or has unstable native execution;
- licensing or data attribution for the bundled assets is unresolved.

Do not rank engines on a pooled score alone. Review false positives and off-target false acceptance first because the product's highest priority is trustworthy memorization feedback.

## 9. Run evidence template

Copy this block into each test run record:

\`\`\`yaml
run_id:
date_utc:
device_model:
android_version:
api_level:
build_fingerprint:
primary_abi:
ram_gb:
free_storage_gb:
battery_percent_start:
thermal_status_start:
engine:
engine_source_commit:
package_coordinate:
package_version:
apk_sha256:
model_version:
model_sha256:
reference_version:
reference_sha256:
telemetry_disabled:
audio_reporting_disabled:
airplane_mode_test:
network_capture_reference:
cold_init_ms:
warm_init_ms:
time_to_first_event_ms:
assessment_rtf:
peak_pss_mb:
battery_percent_end:
thermal_status_end:
crashes:
off_target_false_accepts:
correct_recitation_false_marks:
word_localization_results:
notes:
\`\`\`

Keep all audio test files and consent evidence in an approved local research folder. The default evidence export is metadata/results only, not audio.

## 10. Required next input for device execution

Before a device-specific run, record the exact Android manufacturer/model, Android version, and API level. The simplest collection path is to connect the phone with USB debugging and run the read-only commands in §2. ADB output should omit serial/IMEI and other device identifiers.
