# 06 — Development, Testing & Release Roadmap

- Document ID: QF-RM-001
- Status: **INITIAL GREENFIELD DELIVERY PLAN — stack and MVP approval pending**
- Version: 0.1.0
- Authority: Subordinate to [01 — Master Development Plan](01-master-development-plan.md)

## 1. Purpose

Turn the product requirements and architecture into sequenced engineering work with explicit deliverables, dependencies, and exit gates. Quran First application source code has not yet been created, so the plan begins with product/technical decisions and a clean application bootstrap. Dates and staffing are intentionally not estimated because team capacity and platform choices have not been provided.

## 2. Delivery principles

- Do not start production integration before auditing the real application repository.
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
- Define the application threat model, app integrity/anti-tamper requirements, license/activation model, store billing constraints, and offline grace policy.
- Decide whether first activation and periodic attestation may require internet; audio and AI inference remain local.
- Select target platforms and minimum supported OS/device tiers.
- Compare and select the application framework/runtime using offline AI integration, audio streaming, native SDK interoperability, local storage, testability, maintainability, and team capability.
- Decide whether any backend is needed for non-audio/non-inference functions; do not introduce cloud inference or audio upload.
- Decide model/reference asset packaging and update strategy within the offline requirement.
- Define repository layout, build system, dependency policy, CI, lint/format, and automated test foundation.
- Bootstrap the application codebase with a minimal buildable app shell and a typed boundary for future AI-engine integration.

**Deliverables**
- Approved platform/framework decision (ADR-006).
- MVP scope and target-device matrix.
- Approved application protection threat model and enforcement policy.
- Platform-specific security and store-compliant entitlement design, or explicit decision to defer paid activation.
- Initial system boundary and deployment/asset strategy.
- Greenfield application scaffold and reproducible build.
- CI, lint/format, and test baseline.

**Exit gate**
- Product Owner approves platform/framework and MVP boundaries.
- A clean checkout builds successfully and automated checks run.
- The app shell can start without a cloud service; architecture preserves local-only inference and audio.

### Phase 1 — AI engine and license audit

**Tasks**
- Pin Tilawa, Tasmee, and research reference versions.
- Reproduce model installation and initialization.
- Inspect source, model artifacts, licenses, and dependencies.
- Verify actual on-device inference and network silence.
- Test sample Quran recitations on target devices.
- Record engine input/output capabilities and model limitations.

**Deliverables**
- Engine capability matrix.
- License and asset compliance matrix.
- First offline smoke-test report.
- Recommended POC engine with rationale.

**Exit gate**
- At least one candidate is technically and legally suitable for POC.
- If none qualify, raise an architecture decision; do not substitute a cloud API.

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
- Implement CORRECT / INCORRECT / UNCERTAIN output.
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

### Phase 6 — Progress, entitlement, app access control, and reward

**Tasks**
- Implement local history and progress states.
- Implement the app integrity adapter and app-level access/entitlement guard according to the approved platform design.
- Implement signed local entitlement cache and offline grace only if approved.
- Add tamper, invalid entitlement, service outage, unsupported attestation, reinstall/restore, persistence, and recovery tests.
- Keep all app protection UI inside Quran First; do not use cross-app overlay permissions.
- Define reward policy with Product Owner approval.
- Enforce unique session/reward event.
- Ensure UNCERTAIN cannot penalize.
- Test retries, app restarts, duplicate events, clock changes, and storage failures.

**Deliverables**
- Local progress views and approved lock-state UI/behavior.
- Reward ledger and policy version.
- Idempotency and recovery test report.

**Exit gate**
- App integrity and entitlement handling pass platform-specific tests.
- Temporary outage/unsupported attestation does not cause unjustified permanent lockout.
- Protected actions are enforced below the UI layer; user data remains recoverable.
- No duplicate rewards.
- No penalties on uncertain or unusable audio.
- Rewards only follow approved CORRECT outcomes.

### Phase 7 — Device, app security, privacy, and performance hardening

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
  P5 --> P6[Phase 6: Progress/access control/reward]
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
- Omission, substitution, insertion, repetition, and sequence errors.
- Similar-word/similar-verse confusions.
- Passage boundary and partial recitation.
- Pause, restart, self-correction, and interrupted audio.
- Male/female/child/adult voice samples where appropriate and consented.
- Different recitation pace and microphone/device conditions.
- Noise, clipping, silence, echo, and low volume.
- Unseen reciters and held-out passages.
- Calibration and uncertain coverage.
- Long-session stability and resource use.

See [04 — AI Engine Research & Benchmark](04-ai-engine-research-benchmark.md).

## 7. Product, lock/unlock, and reward test suite

- Passage selection matches the reference.
- Result UI maps to correct ayah/word.
- Uncertain prompts retry and never penalizes.
- Correct outcomes require full target coverage.
- Incorrect outcomes identify only sufficiently supported errors.
- Repeated session finalization does not duplicate rewards.
- App integrity, tampered build, licensing, purchase restoration, offline grace, and recovery scenarios are tested.
- No AI/audio payload is transmitted during integrity validation.
- Reliability Lock false-positive/false-negative behavior is measured against an approved definition.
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
- [ ] App signing, platform integrity, and app-level access enforcement tested.
- [ ] License/entitlement and offline grace policy approved and tested, if applicable.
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
