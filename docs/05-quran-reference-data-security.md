# 05 — Quran Reference, Data & Security Specification

- Document ID: QF-RDS-001
- Status: **BASELINE DRAFT — source and licensing approval pending**
- Version: 0.1.0
- Authority: Subordinate to [01 — Master Development Plan](01-master-development-plan.md)

## 1. Purpose

Define the canonical Quran reference requirements and the privacy/security controls needed for offline recitation assessment. Reference correctness is a safety-critical input: an inaccurate reference can produce an inaccurate evaluation even when speech recognition is functioning correctly.

## 2. Reference scope and governing constraints

- Initial riwayah: Hafs 'an 'Asim (**CONFIRMED**).
- The reference must be versioned, auditable, and checksum-verifiable.
- Text, word segmentation, diacritics, pause signs, and reading notation must not be normalized in ways that erase meaningful distinctions.
- The exact canonical source, edition, redistribution rights, and local representation are **PENDING** approval.
- Tanzil is an identified candidate source, not yet the approved bundled source: https://tanzil.net/

## 3. Reference data layers

Maintain distinct representations rather than a single lossy normalized string.

1. **Canonical display text** — exact approved Uthmani script/orthography for display.
2. **Search/index representation** — derived normalized form for navigation only; must never replace the canonical text.
3. **Word segmentation** — stable word units tied to surah, ayah, and word index.
4. **Recognition alignment representation** — a phonetic/token mapping suitable for the selected engine, preserving required recitation distinctions.
5. **Pedagogical/rule annotations** — only where sourced, reviewed, versioned, and in scope.
6. **Metadata** — source, edition, riwayah, license, checksum, build process, review status.

The mapping from a canonical orthographic word to phonetic/recognition units must be explicit and testable. Do not assume one printed word always maps to one engine token.

## 4. Identity and data model

Recommended stable reference key:

`reference_version_id / riwayah / surah_no / ayah_no / word_index`

Each word record should retain:
- stable word ID;
- canonical text;
- display order;
- source span or character offsets;
- normalized index form (derived);
- phonetic/token alignment metadata (versioned separately);
- source provenance;
- optional rule annotations with source and review status.

Ayah and surah IDs must remain stable within a published reference version. New source editions or corrections create a new version and migration mapping; do not silently mutate prior session references.

## 5. Text integrity validation

Before a reference bundle is accepted:
- verify surah and ayah counts against the approved specification;
- verify verse ordering and identifiers;
- verify expected basmala handling and special cases;
- validate tokenization/word segmentation with Quran-qualified reviewers;
- compare canonical display text to the approved source;
- check diacritics, hamza forms, alif forms, shadda, madd notation, and waqf symbols;
- check special orthographic cases and verse boundary conventions;
- validate word-to-ayah mappings and duplicate/missing IDs;
- compute checksums for source files and packaged assets;
- record reviewer, review date, and approved source version.

No AI evaluation is allowed if the installed reference version has a checksum mismatch or is not marked approved.

## 6. Quran source and licensing

Tanzil is a candidate source identified in research. Before use:
- select the exact text edition and riwayah;
- read current distribution/license terms;
- confirm whether bundling in a commercial application is permitted;
- preserve required attribution and source notices;
- record exact download/source URL, retrieval date, version, and checksum;
- retain the original source file unchanged;
- document transformations and generated files;
- obtain qualified review of the output.

Also audit licenses for translations, audio recitations, phonetic annotations, tajweed datasets, and model reference packs separately. A license for one asset does not automatically cover the rest.

## 7. Offline privacy requirements

The following are hard product constraints:
- no audio upload;
- no cloud AI inference;
- no remote transcription fallback;
- no third-party analytics SDK receiving microphone content;
- no raw audio in crash reporting or diagnostic payloads;
- no network dependency for an assessment once required model/reference assets are installed.

The app should complete a recitation assessment in airplane mode. Model installation/update transport is a separate product decision: the current requirement forbids cloud inference and audio transmission; whether one-time model downloads are allowed is **PENDING**. If the requirement means “no network ever,” package all required assets or supply an approved offline installer.

## 8. Data classification and retention

| Data | Proposed classification | Default handling |
|---|---|---|
| Raw microphone audio | Sensitive personal data | Process in memory; do not persist by default |
| Recognized transcript/word errors | Potentially sensitive learning data | Store locally only under explicit retention policy |
| Practice history | Personal learning data | Local encrypted or OS-protected storage where appropriate |
| Profile identifier | Personal data | Minimize; local pseudonymous ID if account not required |
| Model/reference manifests | Non-user technical metadata | Verify checksum and source |
| Operational metrics | Technical diagnostics | No audio/transcript/identity payload |
| App integrity / entitlement state | Security and license metadata | Store minimum required signals; protect local entitlement state; exact retention and server metadata are pending policy approval |

Exact retention periods, local export, account deletion, and backup behavior are **PENDING** product/privacy approval.

## 9. Security controls

- Request microphone permission only when needed and explain purpose.
- Use least-privilege permissions.
- Keep model assets immutable and verify checksums before loading.
- Protect local user data using platform-supported secure storage/encryption where justified.
- Do not hard-code credentials, API keys, or remote AI endpoints.
- Avoid logging audio, transcript, or identity in production logs.
- Define deletion behavior for audio buffers, temporary files, history, and local profile.
- Validate third-party SDKs for unexpected network access and telemetry.
- Pin dependencies and review supply-chain vulnerabilities.
- Provide a user-visible privacy explanation and consent flow.


## 10. Application protection, integrity, licensing, and store compliance

This section concerns protecting the Quran First app binary and controlling legitimate app/feature access—not locking Quran lessons and not evaluating Quran recitation.

### 10.1 Threat model to approve

- Modified or repackaged APK/IPA.
- App cloned or redistributed outside approved channels.
- Unauthorized premium feature access or license sharing (only if monetization/licensing exists).
- Compromised/rooted/jailbroken devices and emulators.
- Runtime instrumentation, debugging, hooking, or patching.
- False positives caused by unsupported devices, OS updates, platform outages, or network loss.

The actual attacker profile and acceptable enforcement impact are **PENDING**.

### 10.2 Recommended defense-in-depth

| Layer | Android direction | iOS direction | Limitation |
|---|---|---|---|
| Distribution/signing | Play App Signing and verified release signing | Apple code signing and App Store distribution | Protects signing/distribution chain, not every runtime attack |
| Binary hardening | R8 shrink/obfuscation, symbol stripping, dependency hygiene | Release build hardening and symbol control | Raises reverse-engineering cost; not a guarantee |
| Integrity attestation | Play Integrity API | App Attest / DeviceCheck | Platform/server signals; availability and verification flow differ |
| Entitlement | Play Billing / purchase validation if digital goods are sold | StoreKit / In-App Purchase if digital goods are sold | Depends on approved business model and store rules |
| Local state | Android Keystore-protected keys | Keychain/Secure Enclave-backed keys where available | Protects local secrets/keys; does not make a fully compromised OS trustworthy |
| Enforcement | App-level access guard and in-app recovery UI | App-level access guard and in-app recovery UI | Client-only enforcement can be patched |

Do not store a reusable signing key, shared master license, or authoritative entitlement secret in the application package. Any server-issued local entitlement should be cryptographically signed, versioned, time-bounded under an approved grace policy, and verified locally using a public key embedded in the app. Never embed the corresponding private signing key.

### 10.3 Android: Google Play

The Play Integrity API can provide app, account/license, and device integrity verdicts. Google documents that the encrypted response is forwarded to the developer's backend for verification and action. It is designed as one layer in an anti-abuse strategy, not a complete security solution. See:
- [Play Integrity overview](https://developer.android.com/google/play/integrity/overview)
- [Use Play Integrity to detect risky interactions](https://support.google.com/googleplay/android-developer/answer/11395166)

For Quran First:
- request checks at appropriate moments rather than on every screen render;
- verify integrity tokens on a controlled backend;
- never send recitation audio or transcript in integrity requests;
- avoid permanent lockout based only on a single weak/unknown device signal;
- decide how sideloaded builds behave separately from official Play builds;
- use Google Play Billing for digital in-app features/content unless a current documented exception applies: [Payments policy](https://support.google.com/googleplay/android-developer/answer/10281818).

### 10.4 iOS: Apple App Store

Apple App Attest provides a way for an app instance to attest its validity using a device-generated cryptographic key and Apple-backed attestation; the server validates assertions. Apple notes that not all devices support App Attest, so unsupported cases need graceful fallback. See:
- [Establishing app integrity](https://developer.apple.com/documentation/DeviceCheck/establishing-your-app-s-integrity)
- [DeviceCheck](https://developer.apple.com/documentation/DeviceCheck)

For Quran First:
- use public Apple APIs for their intended purposes;
- do not attempt to bypass code signing or platform controls;
- do not hide undocumented functionality from review;
- review downloaded model/asset behavior against current bundle/code rules before implementation;
- use In-App Purchase for digital feature/content unlock where required by guideline 3.1.1;
- provide a graceful App Attest unsupported-device path.

Apple App Review Guidelines: https://developer.apple.com/app-store/review/guidelines/

### 10.5 Overlay and permission decision

Do not use Android `SYSTEM_ALERT_WINDOW`, Accessibility Service, Device Admin, VPN, or cross-app overlay as the general app-lock mechanism. Android documents `SYSTEM_ALERT_WINDOW` as a high-impact permission that very few apps should use and that requires explicit user approval. See [Android permission reference](https://developer.android.com/reference/android/Manifest.permission). Accessibility APIs are separately restricted by Play policy and must not be repurposed for anti-piracy. See [AccessibilityService policy](https://support.google.com/googleplay/android-developer/answer/10964491).

Use a normal in-app lock/recovery screen for the user experience; enforce the decision in the app's access-control/service layer.

### 10.6 Offline behavior and reliability

The product's offline AI requirement remains unchanged: inference and audio stay on device. Platform app attestation and store purchase validation may require internet and platform services. These checks can be separated from AI processing.

The Product Owner must decide:
- whether first activation requires internet;
- how often app integrity/entitlement is refreshed;
- how long a previously verified entitlement works offline;
- what local/free functionality remains available during a temporary outage;
- whether sideloaded distribution is supported;
- what happens when a user restores a purchase or changes device.

A network timeout, platform outage, or unsupported attestation must not automatically be treated as confirmed tampering. A never-online client can only provide best-effort local hardening; it cannot reliably receive remote revocation or strongly prove its own binary integrity.

### 10.7 Store acceptance caveat

Using official platform security APIs is a store-aligned implementation direction, not a guarantee of approval. The complete app, permissions, data practices, billing, SDKs, and user experience are reviewed.

Apple's guidelines require public APIs to be used for their intended purposes, restrict downloading/executing code that changes app functionality, prohibit hidden/undocumented features, and specify in-app purchase requirements for digital unlocks. Google Play's policy similarly restricts digital goods/feature payments to Play Billing unless an exception applies and requires accurate privacy/data disclosures.

Relevant official policies:
- [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- [Google Play Payments policy](https://support.google.com/googleplay/android-developer/answer/10281818)
- [Google Play User Data policy](https://support.google.com/googleplay/android-developer/answer/10144311)

## 11. Offline compliance verification

Offline status must be demonstrated by tests:
1. Install the app and required model/reference assets.
2. Enable airplane mode and verify Wi-Fi/mobile data are disabled.
3. Run full recitation assessment.
4. Capture network traffic in a controlled test environment.
5. Confirm no DNS/HTTP/socket activity carries audio or inference requests.
6. Inspect application logs and crash payloads.
7. Repeat with each third-party SDK enabled.
8. Record device, OS, app/model version, test date, and artifacts.
9. Fail release if an assessment requires a remote service.

A code-path review alone is insufficient.

## 12. Model/reference manifest

Each local asset set should have a manifest similar to:

```json
{
  "manifest_version": 1,
  "asset_id": "hafs-reference-and-engine-bundle",
  "reference": {
    "source": "approved-source-id",
    "version": "version",
    "riwayah": "hafs",
    "sha256": "checksum"
  },
  "engine": {
    "name": "engine-name",
    "version": "verified-version",
    "model_id": "model-id",
    "sha256": "checksum",
    "license": "license-id"
  },
  "offline_required": true
}
```

Use separate manifests for reference and model where lifecycle or license differs. Do not ship placeholder checksums or unverified license IDs.

## 13. Incident and correction handling

If an error is found in canonical text, segmentation, or phonetic mapping:
- suspend affected reference version for new evaluations;
- preserve audit history;
- identify impacted sessions;
- publish a corrected version with a change note;
- provide deterministic migration/re-evaluation policy;
- obtain reviewer approval;
- add regression tests preventing recurrence.

Do not overwrite prior evidence silently.

## 14. Open decisions

- Exact Quran text source/edition and redistribution license.
- Reference reviewer and sign-off procedure.
- Word segmentation and phonetic mapping format.
- Whether any user audio is retained for learner playback.
- Local encryption approach and retention schedule.
- User export/deletion requirements.
- Whether model packs may be downloaded once or must ship bundled.
- Analytics and crash reporting policy under strict offline constraint.
