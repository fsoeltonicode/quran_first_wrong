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

## How to use this repository

- Read the Master Development Plan first.
- Treat **CONFIRMED** as a user-approved constraint/decision; **PROPOSED** as a recommendation; **TO VALIDATE** as a claim or design requiring evidence; **PENDING** as information not yet supplied or decided.
- Do not silently promote a proposal or research claim to a confirmed product capability.
- For changes affecting product behavior, update the PRD and the relevant technical specification, then reconcile the Master Development Plan and roadmap.
- Record consequential decisions in the ADR section of the Master Development Plan (or a future dedicated ADR file).
- Use pull requests for material changes to the SSOT. Do not change the project's offline policy or Quran correctness rules without explicit product-owner approval.
- Model/API availability, model weights, licenses, dataset permissions, and reported performance are time-sensitive; verify at implementation time and record evidence, version, and date.

## Current baseline

- Product: Quran First.
- Initial recitation tradition: Hafs 'an 'Asim.
- AI audio inference: local/on-device only; no cloud inference and no audio upload.
- Primary optimization priority: correctness of memorization and word sequence.
- AI engine: no production engine selected. Tilawa v6 is the leading POC candidate; Tasmee Engine is a challenger; Quran Muaalem is a research/reference candidate.
- Application source code: **not created yet (CONFIRMED)**; Quran First starts as a greenfield application.
- Application framework/platform and backend requirements: **PENDING selection/design**.
- Distraction App Blocking: selected apps stay locked until a Quran task is completed; successful unlock starts a **fixed 30-minute elapsed-time window** (the timer does not pause when the selected app is unused), then targets automatically re-lock (**product decision confirmed; platform implementation pending**).
- Enforcement reliability and limitations must be measured separately for Android and iOS.

## Status and change control

This documentation is an initial baseline distilled from recorded project discussions. It is not proof that the application is implemented or that candidate-engine claims have been independently reproduced. See the audit notes and open decisions in the Master Development Plan.
