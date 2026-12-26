# 06 — Development, Testing & Release Roadmap

- Document ID: QF-RM-001
- Status: **INITIAL GREENFIELD DELIVERY PLAN — stack and MVP approval pending**
- Version: 0.1.0
- Authority: Subordinate to [01 — Master Development Plan](01-master-development-plan.md)

## 1. Purpose

Turn the product requirements and architecture into sequenced engineering work with explicit deliverables, dependencies, and exit gates. Quran First application source code has not yet been created, so the plan begins with product/technical decisions and a clean application bootstrap. Dates and staffing are intentionally not estimated because team capacity and platform choices have not been provided.

## 2. Delivery principles

- Quran First is greenfield; establish the application scaffold and test baseline before feature integration.
- Prove offline behavior early.
- Validate the Quran reference independently from AI.
- Compare candidate engines on identical data.
- Preserve UNCERTAIN behavior to manage ambiguity.
- Do not release reward logic before evaluation correctness and idempotency are tested.
- No stage is complete merely because code compiles; each has evidence-based exit criteria.

## 3. Phase plan

### Phase 0 — Greenfield product and technical foundation

**Tasks**
- Confirm the first MVP scope and priority workflows in [02 — PRD](02-product-requirements.md).
- Confirm the adult self-discipline audience and best-effort personal-device enforcement policy; compare Android and iOS before selecting the first platform.
- Define selected-app blocking requirements: launcher/notification entry, blocker surface, route to Quran First task Activity, task qualification, fixed elapsed-time unlock, automatic re-lock, permission health, and recovery.
- Build a comparative personal-device blocker feasibility POC for Android and iOS before choosing the first platform. On Android, test selected-app launches from icons and notifications, blocker routing, permissions, and foreground re-lock. On iOS, test app selection, shields, authorization, and the fixed-expiry restoration path. In both cases, verify 30-minute elapsed-time behavior and recovery.
- Record OS/device, target launch detection, blocker/shield display, actual re-lock latency, bypass paths, permission revocation, background-execution limits, battery management, and store declarations/entitlements for both candidate platforms.
- Confirm how target groups share a single expiry deadline and how deadline integrity/recovery behaves after reboot or wall-clock changes.
- Confirm supported OS/device tiers for the platform selected by the Product Owner after the comparison.
- Compare and select the application framework/runtime using offline AI integration, audio streaming, native SDK interoperability, local storage, testability, maintainability, and team capability.
- Decide whether any backend is needed for non-audio/non-inference functions; do not introduce cloud inference or audio upload.
- Decide model/reference asset packaging and update strategy within the offline requirement.
- Define repository layout, build system, dependency policy, CI, lint/format, and automated test foundation.
- Bootstrap the application codebase with a minimal buildable app shell and a typed boundary for future AI-engine integration.

**Deliverables**
- Approved first-platform decision (ADR-006) based on Android/iOS feasibility evidence; framework/runtime may remain pending until stack comparison is complete.
- Adult self-discipline MVP scope and selected-platform target-device matrix.
- Approved best-effort personal-device app-blocking policy and fixed 30-minute elapsed-time semantics.
- Platform capability/store-compliance comparison for Android and iOS, with the selected platform and deferred platform documented.
- Reproducible blocker feasibility report for Android and iOS candidates, covering target selection, launch/shield behavior, task routing, 30-minute unlock/re-lock, and measured limitations. Follow the decision protocol in [07 — P0 Platform and Blocker Feasibility](07-p0-platform-feasibility.md).
- Initial system boundary and deployment/asset strategy.
- Greenfield application scaffold and reproducible build.
- CI, lint/format, and test baseline.

**Exit gate**
- Product Owner approves the first platform and MVP boundaries; framework/runtime is separately selected before application bootstrap.
- A clean checkout builds successfully and automated checks run.
- The app shell can start without a cloud service; architecture preserves local-only inference and audio.
- Platform feasibility is known well enough to avoid promising identical hard-lock behavior on Android and iOS.

### Phase 1 — AI engine and license audit

**Current status: IN PROGRESS.** The initial source/package/model/license desk audit is recorded in [08 — P1 AI Engine and License Audit](08-p1-ai-engine-license-audit.md). An Android device is confirmed available for test execution. Use [09 — Android P1 Engine POC Runbook](09-android-p1-engine-poc-runbook.md) for device capture, isolated artifact lanes, offline/privacy checks, and the same-corpus test protocol. Runtime reproduction and physical-device validation have not yet been performed. Android availability is not a final P0 platform decision.

**Tasks**
- Pin Tilawa, Tasmee, and research reference versions only after resolving the current source/documentation versus package-registry version discrepancies.
- Record exact source commits/tags, package coordinates, model/reference versions, checksums, minimum OS versions, and dependency manifests.
- Reproduce candidate installation, model/reference provisioning, and initialization in a clean integration project.
- Inspect source, model artifacts, licenses, notices, transitive dependencies, and all redistributed data assets.
- Configure Tilawa telemetry off and exclude its opt-in audio-reporting path; inspect first-run asset download behavior.
- Verify actual on-device inference and network silence with packet capture; do not rely on documentation claims alone.
- Test a common sample of adult Hafs recitations on physical devices, including correct recitation, omission, substitution, insertion, repetition, sequence deviation, wrong passage, unrelated speech/music, silence, and unusable audio.
- Record SDK output semantics, event ordering, word/ayah localization, uncertainty handling, load time, latency, memory, and failure behavior. Execute Android device tests only after recording the device model, API level, ABI, and build fingerprint.

**Deliverables**
- Current candidate capability and integration matrix.
- Code/model/reference/data license and attribution matrix for exact pinned artifacts.
- Reproducible installation and offline smoke-test report.
- Device and network-capture evidence, using the Android P1 runbook where applicable.
- Preliminary recommended POC engine with rationale; this is not the production-engine selection ADR.

**Exit gate**
- Exact source and package versions are pinned and reproducible; unresolved publication/version mismatches are explained.
- At least one candidate is technically and legally suitable for a POC.
- At least one candidate initializes and performs local inference on a physical device.
- Airplane-mode and network-capture evidence demonstrate no audio, transcript, Quran-position, or inference-payload egress.
- Telemetry/reporting behavior is explicitly configured and privacy compliant.
- Sample recitations demonstrate supported outputs and safe UNCERTAIN behavior.
- License obligations for code, weights, references, and dependencies are documented and approved for the intended distribution.

### Phase 2 — Quran reference foundation

**Tasks**
- Select exact Hafs text source/edition.
- Approve redistribution and bundling rights.
- Build immutable/versioned local reference schema.
- Implement surah/ayah/word IDs and segmentation.
- Add orthographic/tokenization validation tests.
- Review difficult/special cases with qualified Quran reviewers.
- Generate checksums and manifest.

**Deliverables**
- Approved reference package.
- Reference schema and import/build process.
- Validation report and reviewer sign-off.

**Exit gate**
- Reference version and segmentation are approved, reproducible, and checksum-valid.

### Phase 3 — Recognition and alignment POC

**Tasks**
- Implement local audio capture and quality checks.
- Add AI adapter for the leading candidate.
- Process a selected passage end-to-end.
- Capture partial/final recognition and alignment where available.
- Detect omission, substitution, insertion, repetition, and sequence deviation.
- Implement CORRECT / INCORRECT / CONTENT_MISMATCH / UNCERTAIN output plus a separate versioned task-qualification decision.
- Verify airplane-mode behavior.

**Deliverables**
- Demonstrable local POC.
- Sample result records.
- Failure-mode report.
- Automated offline/network tests.

**Exit gate**
- End-to-end assessment works offline on agreed devices.
- No unsupported confidence or invented error text.
- All ambiguous examples can return UNCERTAIN.

### Phase 4 — Benchmark and engine decision

**Tasks**
- Build POC set (target 300), then internal benchmark (target 1,500).
- Collect consented real learner audio and approved annotations.
- Split by reciter to prevent leakage.
- Freeze calibration and held-out test sets.
- Run candidates against same references and recordings.
- Compute WER, precision, recall, false positives, localization, uncertain rate, latency, memory, battery, and thermal behavior.
- Analyze per-class failures and false accusations with qualified reviewers.

**Deliverables**
- Dataset manifest and annotation protocol.
- Reproducible benchmark runner.
- Candidate comparison report.
- Engine selection ADR.

**Exit gate**
- Candidate meets approved acceptance criteria or exceptions are explicitly approved.
- License and offline constraints pass.
- No claim is based solely on vendor metrics.

### Phase 5 — Product integration

**Tasks**
- Integrate selected engine into the approved application framework and bootstrapped codebase.
- Implement passage selection and result UI.
- Integrate reference repository, local session lifecycle, and error presentation.
- Implement retry and recovery.
- Add versioned result/evidence storage.
- Add product analytics only if compatible with strict privacy/offline requirements.

**Deliverables**
- Integrated practice flow.
- User-facing error/uncertainty experience.
- Unit, integration, and UI tests.
- Technical documentation update.

**Exit gate**
- PRD acceptance criteria pass on supported devices.
- Offline tests remain green after integration.

### Phase 6 — Progress, task qualification, fixed unlock window, and reward

**Tasks**
- Implement local history and progress states.
- Implement the Focus Policy Repository and Task Qualification Adapter; a user ending a session must not create a qualification event.
- Implement an idempotent Unlock Grant and persistent Unlock Window Ledger with `unlock_applied_at` and `expires_at`.
- Integrate the platform-specific personal-device app-blocking adapter only after its permission/store model and POC are approved; preserve a platform-neutral interface for future platform work.
- Verify assigned-passage identity and sequence/coverage policy before task qualification; test unrelated speech/music and wrong-passage examples as non-qualifying.
- Schedule re-lock for `unlock_applied_at + 30 minutes`; the timer must continue regardless of target-app usage and the blocker must reapply restrictions while the target is foreground where the OS supports it.
- Add launcher-icon and notification-tap launch tests, permission revocation, service stopped, process death, reboot, clock change, target-app foreground expiry, alternate launch path, and recovery tests.
- Define reward policy with Product Owner approval.
- Enforce unique session/reward event.
- Ensure UNCERTAIN cannot penalize.
- Test retries, app restarts, duplicate events, clock changes, and storage failures.

**Deliverables**
- Local progress views, task qualification, task-based unlock flow, and fixed-window countdown/re-lock UI.
- Reward ledger and policy version.
- Idempotency and recovery test report.

**Exit gate**
- Selected apps are restricted on the supported device matrix before task qualification, with measured best-effort limitations.
- Only a task accepted by the approved task-to-unlock policy grants one unlock. The policy must reject CONTENT_MISMATCH and UNCERTAIN; treatment of imperfect-but-matched recitations remains pending Product Owner approval.
- The same fixed expiry deadline survives app/process termination and device restart; restarting the app does not grant a fresh 30 minutes.
- At the fixed 30-minute elapsed deadline the platform restriction is reapplied; actual relock latency and limitations are measured and documented.
- If enforcement permission is revoked or fails, app clearly reports ENFORCEMENT_DEGRADED instead of claiming the target is blocked.
- No duplicate rewards.
- No penalties on uncertain or unusable audio.
- Rewards only follow approved CORRECT outcomes.

### Phase 7 — Device, app-blocking reliability, privacy, and performance hardening

**Tasks**
- Test low/mid/high device tiers after target matrix approval.
- Measure model load, latency, RTF, memory, CPU, battery, heat, and long-session stability.
- Verify behavior through airplane mode and network capture.
- Test permissions, data deletion, local storage, dependency vulnerabilities, and crash logging.
- Validate accessibility and app lifecycle behavior.

**Deliverables**
- Device compatibility matrix.
- Performance report.
- Offline/privacy test evidence.
- Security and dependency review.

**Exit gate**
- Supported device envelope is explicit.
- No audio/inference egress.
- Performance and resource thresholds approved.

### Phase 8 — Release readiness

**Tasks**
- Complete regression and exploratory testing.
- Verify Quran reference and model manifests/checksums.
- Review all licenses, attribution, privacy copy, user consent, and store disclosures.
- Validate upgrade/rollback and data migration.
- Prepare support and issue-triage process.
- Obtain Product Owner release approval.

**Deliverables**
- Release candidate.
- Release checklist and sign-offs.
- Known limitations and support notes.
- Versioned documentation snapshot.

**Exit gate**
- All critical issues closed or explicitly accepted.
- Release approval recorded.

## 4. Workstream dependencies

```mermaid
flowchart TD
  P0[Phase 0: Greenfield foundation] --> P1[Phase 1: Engine/license audit]
  P0 --> P2[Phase 2: Quran reference]
  P1 --> P3[Phase 3: Recognition POC]
  P2 --> P3
  P3 --> P4[Phase 4: Benchmark]
  P4 --> P5[Phase 5: Product integration]
  P2 --> P5
  P5 --> P6[Phase 6: Task qualification/fixed window/relock/reward]
  P5 --> P7[Phase 7: Hardening]
  P6 --> P8[Phase 8: Release]
  P7 --> P8
```

Some workstreams can overlap, but no release gate may bypass its dependencies.

## 5. Reference-data test suite

- Validate surah/ayah counts and ordering.
- Validate approved display text and diacritics.
- Validate word IDs, segmentation, and mappings.
- Validate special orthographic and waqf cases.
- Validate reference checksum and manifest.
- Test migrations between reference versions.
- Reject unapproved or mismatched reference packages.

See [05 — Quran Reference, Data & Security](05-quran-reference-data-security.md).

## 6. AI test suite

- Correct passage under clean audio.
- Omission, substitution, insertion, and sequence errors.
- Similar-word/similar-verse confusions.
- Passage boundary and partial recitation.
- Pause, restart, self-correction, and interrupted audio.
- Adult voice samples matching the first-release audience; future age groups require separate product and dataset approval.
- Different recitation pace and microphone/device conditions.
- Noise, clipping, silence, echo, and low volume.
- Unseen reciters and held-out passages.
- Calibration and uncertain coverage.
- Long-session stability and resource use.

See [04 — AI Engine Research & Benchmark](04-ai-engine-research-benchmark.md) and [08 — P1 AI Engine and License Audit](08-p1-ai-engine-license-audit.md).

## 7. Product, lock/unlock, and reward test suite

- Passage selection matches the reference.
- Result UI maps to correct ayah/word.
- Uncertain prompts retry and never penalizes.
- Task qualification requires assigned-passage identity, required target coverage, and word/sequence criteria. Exact unlock eligibility for imperfect recitations is a pending product decision.
- Unrelated speech/music and a different passage never qualify as task completion. The task-to-unlock policy must separately define whether a matched but imperfect recitation can qualify and whether Finish is required.
- Incorrect outcomes identify only sufficiently supported errors.
- Repeated session finalization does not duplicate rewards.
- Task qualification, the full 30-minute elapsed window, launcher-icon and notification entry paths, blocker routing, expiry while target is foreground, target never opened, app/process death, reboot, clock changes, permission revocation, and bypass paths are tested.
- No unrelated app-usage history, Quran transcript, or audio is collected or transmitted.
- App-blocking enforcement pass rate, missed locks/unlocks, false blocks, permission-health failures, and relock latency are measured for each supported device tier; the deferred platform is tested when it enters implementation.
- Crash or app termination during reward persistence is recoverable.
- Local history remains accessible offline.

See [02 — Product Requirements](02-product-requirements.md).

## 8. Privacy and offline test suite

- Assessment with airplane mode after installation.
- Network capture during full recitation flow.
- Verify no audio/transcript in telemetry or crash reports.
- Verify third-party SDK network behavior.
- Verify microphone permission and lifecycle.
- Verify local deletion and retention behavior.
- Verify model/reference checksum failures block use.
- Verify no remote fallback when model is unavailable.

See [05 — Quran Reference, Data & Security](05-quran-reference-data-security.md).

## 9. Definition of done for a feature

A feature is done only when:
- requirement and status are documented;
- design and data contracts are reviewed;
- implementation is integrated into the actual codebase;
- automated tests cover normal, edge, and failure cases;
- privacy/offline implications are verified;
- user-facing behavior and limitations are documented;
- no unresolved critical defect remains;
- evidence is attached to the PR or release record;
- affected SSOT documents and cross-links are updated.

## 10. Release checklist

- [ ] First platform (Android or iOS), adult audience, and supported device matrix approved.
- [ ] Application framework and supported devices approved.
- [ ] Production engine and model version approved.
- [ ] Engine, weights, and data licenses reviewed.
- [ ] Quran reference source, edition, and version approved.
- [ ] Reference checksums verified.
- [ ] Word segmentation and special cases reviewed.
- [ ] Benchmark acceptance criteria passed or exceptions signed off.
- [ ] UNCERTAIN behavior tested.
- [ ] Offline/network capture passed.
- [ ] No audio in telemetry/crash reports.
- [ ] Selected apps are restricted until a task qualifies; launcher and notification entry paths are tested on the selected platform.
- [ ] A fixed 30-minute elapsed-time window starts only after successful platform unlock and automatically re-locks targets at expiry.
- [ ] Enforcement degradation and permission revocation are visible and tested.
- [ ] Android and iOS limitations are accurately disclosed; no unsupported hard-lock claims.
- [ ] Store billing path complies with the approved business model.
- [ ] Reward idempotency passed.
- [ ] Long-session and thermal tests passed.
- [ ] Upgrade/migration/rollback tested.
- [ ] Product Owner release approval recorded.

## 11. Status tracking

Record each work item with:
- ID and title;
- owner;
- status (PENDING / IN PROGRESS / BLOCKED / DONE);
- dependency;
- evidence/PR link;
- acceptance criteria;
- decision or blocker.

Do not assign delivery dates until team capacity, target platforms, and the approved technology stack are known.
