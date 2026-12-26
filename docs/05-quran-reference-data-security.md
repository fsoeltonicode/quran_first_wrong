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
| Lock state and transition history | Personal learning/control state (classification pending) | Local persistence is the default proposal; exact retention, access, integrity, and sync policy are pending Product Owner approval |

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

## 10. Lock-state data and offline security (requirements pending)

If Lock/Unlock and Reliability Lock create persistent user or learning state, the implementation must define:
- the minimum data stored for each lock and transition;
- the policy/model/reference version that caused the state;
- integrity and idempotency protections against duplicate or partial transitions;
- local retention, deletion, and recovery behavior;
- whether any future multi-device synchronization exists (not assumed in this offline baseline);
- how policy updates affect existing locked states.

The default architecture must not send lock state, learner audio, or inference evidence to a cloud service. Exact classification, encryption, retention, and recovery rules remain **PENDING** until the Lock/Unlock and Reliability Lock semantics are approved in [02 — Product Requirements](02-product-requirements.md).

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
