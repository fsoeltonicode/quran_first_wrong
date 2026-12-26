# Quran First — Project Documentation

> **Single source of truth (SSOT)** for the Quran First product and engineering project.

The authoritative project plan is [01 — Master Development Plan](docs/01-master-development-plan.md). All other documents are subordinate specifications and must remain consistent with it.

## Documentation map

1. [Master Development Plan](docs/01-master-development-plan.md) — vision, scope, governing principles, roadmap, gates, and decisions.
2. [Product Requirements & Feature Specification](docs/02-product-requirements.md) — users, features, workflows, business rules, and acceptance criteria.
3. [Technical Architecture & Database Design](docs/03-technical-architecture.md) — runtime architecture, components, interfaces, data model, and deployment constraints.
4. [AI Engine Research & Benchmark Specification](docs/04-ai-engine-research-benchmark.md) — candidates, evidence ledger, benchmark protocol, metrics, and selection gate.
5. [Quran Reference, Data & Security Specification](docs/05-quran-reference-data-security.md) — canonical Quran reference, text/word alignment, data governance, privacy, and offline compliance.
6. [Development, Testing & Release Roadmap](docs/06-development-testing-release-roadmap.md) — work breakdown, dependencies, exit criteria, QA, and release readiness.
7. [P0 Platform and Blocker Feasibility](docs/07-p0-platform-feasibility.md) — Android/iOS personal-device comparison, source-backed constraints, POC plan, and P0 exit gate.
8. [P1 AI Engine and License Audit](docs/08-p1-ai-engine-license-audit.md) — refreshed source/package/license desk audit, current candidate dispositions, version discrepancies, privacy controls, and P1 exit gate.
9. [Android P1 Engine POC Runbook](docs/09-android-p1-engine-poc-runbook.md) — physical Android device facts, isolated engine lanes, offline/privacy tests, performance measures, and run evidence template.

## How to use this repository

- Read the Master Development Plan first.
- Treat **CONFIRMED** as a user-approved constraint/decision; **PROPOSED** as a recommendation; **TO VALIDATE** as a claim or design requiring evidence; **PENDING** as information not yet supplied or decided.
- Do not silently promote a proposal or research claim to a confirmed product capability.
- For changes affecting product behavior, update the PRD and the relevant technical specification, then reconcile the Master Development Plan and roadmap.
- Record consequential decisions in the ADR section of the Master Development Plan (or a future dedicated ADR file).
- Use pull requests for material changes to the SSOT. Do not change the project's offline policy or Quran correctness rules without explicit product-owner approval.
- Model/API availability, model weights, licenses, dataset permissions, and reported performance are time-sensitive; verify at implementation time and record evidence, version, and date.
- Candidate-engine numbers must be interpreted only within their own benchmark protocols; see the P1 audit before comparing or pinning an SDK.

## Current baseline

- Product: Quran First.
- Initial recitation tradition: Hafs 'an 'Asim.
- AI audio inference: local/on-device only; no cloud inference and no audio upload.
- Primary optimization priority: correctness of memorization and word sequence.
- AI engine: no production engine selected. P1 desk audit identifies Tilawa v6 as the lead POC candidate, Tasmee Engine as an active challenger, and Quran Muaalem as a research/reference candidate. Exact runtime artifact versions, on-device behavior, and legal approval remain pending. An Android device is available for the P1 test run, but its exact model/API level is pending and this does not decide the first-release platform.
- Application source code: **not created yet (CONFIRMED)**; Quran First starts as a greenfield application.
- Initial audience: **adults practicing self-discipline on their own phones (CONFIRMED)**.
- First-release platform: **PENDING comparison and Product Owner decision**. Android and iOS personal-device feasibility must be compared before selecting the implementation order. The app framework and backend requirements remain **PENDING**.
- Personal-device app blocking: **best-effort without device-owner/MDM provisioning (CONFIRMED)**. Platform-specific permissions may be revoked and enforcement may be bypassed or degraded.
- Distraction App Blocking: selected apps stay restricted until a Quran task qualifies; a successful platform unlock starts a **fixed 30-minute elapsed-time window** (not active-use time), then targets are automatically restricted again (**product decision confirmed; platform implementation pending**).
- Launcher-icon and notification entry behavior, including showing a blocker and routing to Quran First, is a **proposed platform-specific UX to validate in the blocker POC**, not a confirmed cross-platform capability.

## Status and change control

This documentation is an initial baseline distilled from recorded project discussions. It is not proof that the application is implemented or that candidate-engine claims have been independently reproduced. See the audit notes and open decisions in the Master Development Plan and the phase reports.
