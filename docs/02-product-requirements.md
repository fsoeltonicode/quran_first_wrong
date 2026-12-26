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
| F-019 | Application integrity and anti-tampering protection | **PROPOSED — detailed threat model pending** | MVP security foundation |
| F-020 | License / activation / entitlement management | **PENDING business model** | Before protected or paid access is released |
| F-021 | Application lock / unlock and recovery policy | **PENDING enforcement policy** | Before production distribution |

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
| NFR-08 | Application integrity and anti-tamper defense-in-depth | **PROPOSED** |
| NFR-09 | Store-compliant purchase, entitlement, and unlock flow | **PENDING business model** |
| NFR-10 | Local AI/audio privacy preserved when app integrity is verified online | **CONFIRMED constraint / implementation pending** |


## 12. Application protection, integrity, license, and lock/unlock

The Product Owner clarified that application lock refers to protecting the Quran First app itself—not locking Quran lessons or using AI confidence to block recitation.

### Scope to specify

| Area | Requirement / question | Status |
|---|---|---|
| App authenticity | Detect whether the app is a genuine build from the intended distribution channel | **PROPOSED** |
| Tamper / repackaging | Detect or raise the cost of modified/repackaged app binaries | **PROPOSED** |
| Device signals | Decide how rooted/jailbroken, emulator, compromised OS, or unsupported device signals are treated | **PENDING** |
| License / entitlement | Decide whether there are paid features, subscriptions, device activations, organizational licenses, or no licensing lock at all | **PENDING** |
| Lock target | Which app capabilities are restricted when integrity or entitlement checks fail? Preserve user data and public/free functionality where possible | **PENDING** |
| Unlock path | Official store reinstall/update, restore purchase, sign-in/license refresh, or support/recovery process | **PENDING** |
| Offline grace | Decide how long a verified entitlement may be used offline and what happens after expiry | **PENDING** |
| Failure policy | Distinguish confirmed tampering/revocation from temporary network failure, unsupported attestation, and service outage | **PENDING** |
| Audit / privacy | Define what integrity metadata is sent, retained, and disclosed; never send audio or recitation transcripts | **CONFIRMED constraint / details pending** |
| Store compliance | Use platform APIs and payment mechanisms appropriate to each store and business model | **REQUIRED; implementation pending** |

### Recommended design constraints

- Do not use cross-app overlays, Android `SYSTEM_ALERT_WINDOW`, Accessibility Service, Device Admin, or other invasive privileges to enforce app protection.
- Use a normal in-app lock/recovery screen for user feedback; enforce restrictions in the domain/access-control layer.
- Do not rely on UI hiding, client-only checks, or a hard-coded secret as the protection boundary.
- Use platform app integrity mechanisms where applicable: Google Play Integrity on Android and App Attest/DeviceCheck on iOS, with backend verification as required by each platform.
- Keep AI inference, model execution, and recitation audio local. Attestation/entitlement requests may transmit only the minimum app/device/purchase metadata needed for verification.
- A temporary network failure or unsupported attestation must not be interpreted automatically as confirmed piracy.
- Do not block access to a user's locally stored learning data merely because an integrity service is temporarily unavailable.
- If digital functionality/content is sold inside store-distributed apps, use the relevant store billing system unless a documented policy exception applies.

### Store-specific policy guardrails

- Apple: use public APIs for their intended purpose; do not download/execute code that changes app functionality; do not hide undocumented features; use In-App Purchase for digital features/content unlock where required. See [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/), particularly 2.5 and 3.1.
- Google Play: Play Integrity provides app/account/device signals and expects backend validation of tokens. Google Play Billing is required for digital app functionality/content unless policy exceptions apply. See [Play Integrity](https://developer.android.com/google/play/integrity/overview) and [Payments policy](https://support.google.com/googleplay/android-developer/answer/10281818).

### Acceptance criteria to define before implementation

- Valid signed official app build is accepted.
- Tampered or unrecognized build is handled according to a documented risk policy.
- Valid purchase/entitlement can be restored using the platform-approved flow.
- Temporary network/service outage follows a bounded, user-friendly offline grace policy.
- No app-integrity failure causes deletion or corruption of Quran/reference/progress data.
- Lock state survives restart and cannot be bypassed merely by dismissing a UI overlay.
- Protected actions are guarded at service/domain boundaries.
- No recitation audio, transcript, or AI inference payload is sent during integrity verification.
- Store billing and privacy declarations match actual product behavior.

**Important:** store approval is never guaranteed by adding a security SDK. The complete app, permissions, disclosures, SDKs, and payment flow are reviewed.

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
| NFR-01/NFR-02 offline/privacy | [05](05-quran-reference-data-security.md) | [06](06-development-testing-release-roadmap.md) §8 |
| F-019/F-020/F-021 app protection and entitlement | [03](03-technical-architecture.md) §12 and [05](05-quran-reference-data-security.md) §§10–11 | [06](06-development-testing-release-roadmap.md) §§7–9 |

## 15. Open product decisions

- Confirm target user segments and minimum supported device.
- Confirm and approve the MVP feature inventory in this PRD before application implementation begins.
- Confirm account/backend need without violating local inference/audio constraints.
- Approve exact reward policy.
- Decide whether tajweed belongs in a separate later module.
- Approve passage assignment and memorization-review workflows.
