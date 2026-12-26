# 08 — P1 AI Engine and License Audit

- Document ID: QF-P1-AUD-001
- Status: **P1 IN PROGRESS — desk audit completed; reproducible install, runtime, and device validation pending**
- Version: 0.1.0
- Audit date: 2026-12-26
- Authority: Subordinate to [01 — Master Development Plan](01-master-development-plan.md), [04 — AI Engine Research & Benchmark](04-ai-engine-research-benchmark.md), and [06 — Development Roadmap](06-development-testing-release-roadmap.md)

## 1. Executive result

The source, model, published documentation, and license desk review was refreshed against the upstream repositories and package/model registries on 2026-12-26.

**Preliminary P1 recommendation:**
- Keep **Tilawa v6 / `@tilawa/core` 3.0.0** as the leading candidate for the first controlled integration POC, subject to resolving the native Android artifact/version and packaging inconsistencies.
- Keep **Golden Quran Tasmee Engine** as an active challenger. Its small C runtime, bundled model, cross-platform wrappers, and exact-word planted-error result make it important to test on the same audio set as Tilawa.
- Keep **Quran Muaalem v3_2** as a research/reference candidate, not a first mobile-runtime candidate. Its 2.42 GB model and custom QML 1.0 conditions make it a separate feasibility and legal workstream.

This is **not** a production engine decision. The public benchmark protocols are not equivalent, reported results have not been independently reproduced by Quran First, and no real-device test or network capture has been performed in this project. P1 remains open until the gates in §8 pass.

## 2. Product constraints applied to this audit

The following requirements are treated as fixed:
- Initial recitation reference is Hafs 'an 'Asim.
- Memorization correctness and word/sequence order outrank model size or speed.
- AI inference and audio evaluation must run locally.
- Recitation audio must not be uploaded.
- A model may be large where accuracy justifies the device cost.
- No production engine is selected until reproducible tests and license review pass.

The user's first release platform is still **PENDING** under P0. The Product Owner has confirmed that an Android device is available for the P1 engine POC. This permits Android device validation to proceed, but it does not by itself select Android as the first-release platform or replace the comparative P0 decision.

## 3. Candidate comparison

| Candidate | Current source / package snapshot | Evidence relevant to Quran First | Main risks | P1 disposition |
|---|---|---|---|---|
| Tilawa v6 | `@tilawa/core` 3.0.0; native Android SDK described as `dev.tilawa:tilawa-android:3.0.0`; Flutter wrapper `tilawa_sdk` 3.0.0 | Vendor reports 93.3% error precision on a 388-clip real-learner set, with 42 of 70 mistakes caught and 3 false positives; 83.5% of planted mistakes caught on phone-degraded audio; streaming word tracking and local verifier | Real-learner error recall in that set is 60%; native SDK is labelled experimental; Maven metadata and Android README are inconsistent; model/reference first-run downloads and telemetry are on by default | **Lead POC candidate, not selected** |
| Golden Quran Tasmee Engine | Current source repository README/build configuration says 0.7.0; the current Sonatype details page exposes Android AAR 0.4.9; the current PyPI package page quick-start shows 0.6.0 | Portable C11 engine, Android and iOS wrappers, Flutter path; model about 25 MB; vendor reports 94.3% exact localization on a specific planted similar-ayah single-word challenge | Best headline result is a narrow planted-error test; 1.9% of correct-recitation clips had at least one word marked; Maven version does not match source README/build config; model has CC BY-SA 4.0 terms | **Active challenger** |
| Quran Muaalem v3_2 | Hugging Face model `obadx/muaalem-model-v3_2`; model card declares `qml-1.0` | Large Quran-specific research/reference model and annotated-data ecosystem | 2.42 GB weights; no production mobile SDK demonstrated in the reviewed material; non-standard license adds product-wide obligations | **Research/reference only** |

### 3.1 Tilawa v6 — findings

The upstream project currently identifies Tilawa v6 as `@tilawa/core` 3.0.0. The Lite set is reported as 41.7 MB total: a 25.7 MB streaming acoustic model, 13.7 MB local acoustic verifier, and a 2.3 MB packed Hafs reference. The current README reports:
- Real-learner set: 388 clips; 70 mistakes; 42 detected; 3 false positives; 93.3% precision in declared mode. This implies 60% recall within that mistake set (42/70), not 93.3% overall accuracy.
- Phone-degraded planted-error set: 444/532 mistakes caught (83.5%) with 7 false warnings.
- Continuous clean recitation: 560 minutes across 15 reciters and a separate 7.5-hour run; false warnings are still reported.
- The project states Hafs-only support and identifies fast hadr and children's voices as unsupported. These exclusions must not be silently generalized to all adults or recitation styles.

The Android native SDK documentation describes an embedded QuickJS/ONNX runtime, minSdk 24, a first-run model/reference download, and anonymous telemetry enabled by default. The SDK supports disabling telemetry through `TilawaOptions(telemetry = false)`. The upstream reporting feature can create and send an audio clip only after an explicit report/consent flow; Quran First must not integrate or enable that upload path because the product constraint is no audio upload.

**Version and documentation discrepancy:** the upstream root README and Android SDK README refer to Android artifact 3.0.0 and `packages/tilawa-core/package.json` is 3.0.0, while the Maven Central metadata surfaced during this audit still displayed 2.5.1. In addition, portions of the Android SDK README still describe a 24.7 MB model, an 8.5 MB reference, and v3 test fixtures, whereas the current root README and NOTICE describe the v6 41.7 MB set. This may reflect publication/indexing lag or stale native-SDK documentation; it is not resolved by a source README alone.

**Integration conditions:** verify the exact Android AAR and iOS/Flutter package revision that is actually retrievable; inspect the packaged model/reference and SHA-256 manifest; explicitly disable telemetry; omit opt-in audio reporting; document first-install asset delivery; and verify that the full flow runs in airplane mode after assets are provisioned. Do not infer native runtime readiness from the npm package release.

Vendor performance numbers for the Android SDK are measured on an Android 14 emulator, not a physical Android phone. The README reports approximately 77–80 ms processing per audio second for back-to-back 16 kHz input and 154–186 ms per audio second from real-time pushes in its emulator setup. Treat these as setup-specific observations, not Quran First device performance.

### 3.2 Golden Quran Tasmee Engine — findings

The current repository describes a C11 engine with Kotlin/Android and Swift/iOS wrappers, plus Flutter, web, Python, and C usage paths. It describes a streaming Zipformer2 CTC model with 47 Hafs phoneme tokens, approximately 25 MB INT8 weights, and a small engine library. The README states Android minSdk 24 and iOS 15+.

The current README's memorization benchmark reports:
- 1,075 recordings / 110 minutes from five EveryAyah reciters not seen in training;
- 167 similar-ayah pairs used to form 1,670 single-word planted-error cases;
- 94.3% of planted mistakes localized to the exact word;
- 1.9% of correct-recitation clips had at least one word marked (0.4% of words marked incorrectly).

This is useful evidence for word localization, but it is a narrow, deliberately constructed single-word/similar-ayah evaluation. It does not establish 94.3% recall across natural learner errors, all omission/insertion/repetition patterns, off-target speech, or complete assigned-passage qualification. The 1.9% clip-level false-mark rate also needs review against Quran First's high-precision priority. Tajweed subtests are separate, narrow, and are not evidence of comprehensive tajweed grading.

**Version discrepancy:** the current repository README and `android/tasmee/build.gradle.kts` set the release version to 0.7.0, while the current Sonatype details page exposes AAR 0.4.9. The current PyPI package page separately shows 0.6.0, while the repository source/build configuration says 0.7.0. These are distinct distribution channels and must not be assumed to be binary-equivalent. An older search-index snippet still returned 0.4.6, showing registry search snippets can lag the live artifact page. For the Android POC, treat Maven 0.4.9 as the currently visible published-AAR baseline and test source 0.7.0 in a separate reproducible build track; compare API, packaged model/data and checksums before treating them as equivalent.

**Integration conditions:** verify Android AAR and iOS Swift package at the same tag; confirm the packaged model and span/token assets; run on-device inference with audio captured locally; capture network traffic; test model/reference consistency; and test the complete error classes needed by Quran First. The public README describes no network use, but Quran First must verify this with a real network capture.

### 3.3 Quran Muaalem v3_2 — findings

The current Hugging Face model repository lists a 2.42 GB `model.safetensors` file and declares license identifier `qml-1.0`. The reviewed model usage instructions demonstrate Transformers-based inference; no maintained production Android/iOS SDK or mobile runtime path was established in this desk audit.

QML 1.0 is not plain Apache-2.0. It incorporates Apache-2.0 with additional conditions, including:
- a prominent AI advisory notice before first use and continuously reachable afterwards, in every interface language and also Arabic; the notice must say the model can err, is for assistance only, is not to be relied on, and is not a replacement for an authorized/proficient Quran teacher because Quran is received through oral transmission;
- a Sharia-compliance condition;
- a prohibition on advertisements and ad-serving / ad-attribution / advertising-tracking code in the covered product;
- if fees are charged, defined no-cost access paths, including an automatic route for users in World Bank low-income and lower-middle-income economies and an in-app route for people unable to pay.

These are material product obligations, not merely attribution text. They require Product Owner and qualified legal review before any use in a distributed or monetized app. The model remains useful for research/reference comparison, but its size and license conditions make it unsuitable as the default first mobile candidate at this stage.

## 4. License and data-rights matrix

| Asset | Desk-audit terms | Required action before distribution |
|---|---|---|
| Tilawa v6 SDK and v6 weights | MIT, according to upstream LICENSE and NOTICE | Include full MIT notice; pin exact SDK/model revision; verify all transitive and embedded third-party notices |
| Tilawa v6 Quran reference | Derived from Tanzil Uthmani text, CC BY 3.0 | Preserve verbatim text obligations, attribution, source link, and applicable notice; validate exact reference asset provenance |
| Tasmee engine code | Unlicense / public-domain dedication | Preserve provenance and inspect bundled third-party components/notices |
| Tasmee model weights | CC BY-SA 4.0 | Include attribution and license; do not redistribute a changed/retrained/derived model under incompatible terms; obtain legal review of the project's interpretation when embedding unchanged model weights |
| Tasmee token/span data | Derived from Tanzil Quran text, CC BY 3.0 | Include Tanzil attribution/source and verify data build reproducibility |
| Quran Muaalem model | QML 1.0 (Apache-2.0 base plus additional conditions) | Do not bundle until product-wide obligations and use case are explicitly approved |
| Training/evaluation datasets | Multiple upstream licenses and contributor-consent conditions | Review each version's dataset card, terms, consent and redistribution rights; never assume the model license grants rights to redistribute source audio |

This is a technical license inventory, not a legal opinion. Ambiguous model-derivative, dataset, or product-wide obligations require review by qualified counsel before release.

## 5. Comparison discipline

The headline numbers above must not be ranked as if they came from one benchmark:
- Tilawa's 93.3% is **precision** among declared detections in a specific real-learner clip set; its reported recall for the 70 mistakes is 42/70.
- Tilawa's 83.5% is detection of planted mistakes in phone-degraded sessions.
- Tasmee's 94.3% is exact-word localization of a specific set of planted, single-word similar-ayah substitutions.
- Tasmee's 1.9% is the share of correct-recitation clips with any word marked, not a word-level false-positive rate.
- Muaalem paper/dataset metrics are research-protocol-specific and not directly comparable to a mobile memorization engine benchmark.

The POC and benchmark must put both engines through the same frozen set of adult Hafs recitations, including correct passages, omission, substitution, insertion, repetition, sequence deviation, partial attempts, wrong passages, unrelated speech/music, silence, and noisy/unusable audio. Report precision, recall, off-target false acceptance, word localization, UNCERTAIN rate, latency, memory, battery, and thermal behavior separately.

## 6. Privacy and offline controls required for the POC

### Tilawa
- Set `telemetry = false` explicitly at initialization.
- Do not add the opt-in error-reporting / audio-report path.
- Inspect the Android manifest and iOS/Flutter entitlements for network permissions and runtime behavior.
- Identify exactly where model and reference assets are retrieved from on first install; test an approved mirror or bundled-asset strategy.
- Verify no audio, transcript, Quran position, or task result leaves the device during normal and failure flows.

### Tasmee
- Confirm the runtime has no network path, then independently verify with device network capture.
- Inspect the final AAR / iOS package for unexpected permissions and packaged files.
- Verify all model and reference assets are local and checksum-pinned.

### Both
- Run installation and asset provisioning with network enabled, then complete repeated recitation sessions in airplane mode.
- Capture outbound traffic during initialization, listening, inference, error handling, app restart, and model reload.
- Treat any unexplained network request as a P1 blocker until explained and approved.
- No cloud inference or audio-upload fallback is allowed.

## 7. P1 work status

| Work item | Status | Evidence / blocker |
|---|---|---|
| Refresh public source, model, package and license desk audit | **DONE** | Current upstream README, native integration docs, license files and package/model pages reviewed 2026-12-26 |
| Establish preliminary candidate dispositions | **DONE — preliminary only** | Tilawa lead POC candidate; Tasmee active challenger; Muaalem research only |
| Pin exact reproducible release artifacts and checksums | **PENDING** | Tilawa Android v6 source docs 3.0.0 vs Maven 2.5.1; Tasmee source 0.7.0 vs Maven 0.4.9, while PyPI package page shows 0.6.0 |
| Reproduce installation and initialization | **PENDING** | Quran First source scaffold does not exist yet; no reproducible app build in this repository |
| Inspect complete transitive dependency/SBOM and final APK/IPA contents | **PENDING** | Requires pinned artifacts and an integration build |
| Verify physical-device on-device inference | **PENDING** | Android device availability is confirmed for the P1 POC; exact model, Android API level, and ABI are still pending, and no on-device run has yet been completed |
| Verify airplane-mode inference and network silence | **PENDING** | No runtime packet capture performed |
| Run identical sample recitations on both engines | **PENDING** | Requires reproducible candidate builds and a frozen POC sample set |
| Complete legal approval for the exact packaged assets | **PENDING** | Desk inventory is not a legal sign-off |

## 8. P1 exit gate

P1 may be marked complete only when all of the following evidence exists:
1. Exact source commits, release tags, package coordinates, model versions, reference versions, checksums, and dependency manifests are pinned.
2. At least one candidate installs and initializes reproducibly in the intended application runtime.
3. Local inference is demonstrated on a physical device in the approved platform matrix.
4. Airplane-mode tests pass after approved asset provisioning; packet capture shows no audio, transcript, Quran position, or inference payload egress.
5. Tilawa telemetry is disabled and its opt-in audio-report path is excluded, or an equivalent privacy-approved configuration is demonstrated.
6. A common smoke set demonstrates correct handling of correct recitation, omission, substitution, insertion, repetition, sequence deviations, wrong passage, unrelated speech/music, silence, and uncertain audio.
7. License and attribution obligations for the exact code, weights, reference assets, and dependencies are documented and approved for the intended distribution/business model.
8. A reproducible P1 report is linked to the integration PR; the recommended POC engine is recorded without claiming production selection.

## 9. Upstream source register

- Tilawa repository and current engine overview: https://github.com/yazinsai/tilawa
- Tilawa Android native SDK guide: https://github.com/yazinsai/tilawa/blob/main/packages/tilawa-android/README.md
- Tilawa v6 notices and dataset provenance: https://github.com/yazinsai/tilawa/blob/main/NOTICE.md
- Tilawa telemetry behavior and opt-out: https://github.com/yazinsai/tilawa/blob/main/docs/telemetry.md
- Tilawa Android Maven metadata: https://central.sonatype.com/artifact/dev.tilawa/tilawa-android
- Tilawa core npm release: https://www.npmjs.com/package/@tilawa/core
- Tasmee repository, benchmark, and integration guidance: https://github.com/Golden-Quran/tasmee-engine
- Tasmee model license: https://github.com/Golden-Quran/tasmee-engine/blob/main/MODEL_LICENSE.md
- Tasmee NOTICE and training-data credits: https://github.com/Golden-Quran/tasmee-engine/blob/main/NOTICE
- Tasmee Maven metadata (current details page surfaced 0.4.9): https://central.sonatype.com/artifact/org.goldenquran/tasmee-engine
- Tasmee Python package/release channel (currently surfaced 0.6.0; not the Android AAR): https://pypi.org/project/tasmee/
- Quran Muaalem model card and model files: https://huggingface.co/obadx/muaalem-model-v3_2
- Quran Muaalem QML 1.0 license: https://huggingface.co/obadx/muaalem-model-v3_2/blob/main/LICENSE

---
