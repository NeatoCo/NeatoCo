# Engineering case studies | NeatoCo

Five anonymized case studies from active, AI-assisted software development. The focus is the decision, evidence and limits of what was demonstrated—not the underlying products. Evidence reviewed in December 2026 includes private workflow results, versioned engineering records, test reports and benchmark artifacts. Source identifiers and raw inputs are intentionally withheld. Results are cross-checked against those records; they are not independently certified or newly rerun for this publication.

## Evidence at a glance

| Case | Observed result | Evidence type | Maturity |
| --- | --- | --- | --- |
| [1. Commercial SaaS development](#1-commercial-saas-development) | 3 successful hosted workflow runs | Platform-recorded workflow and job status | Isolated synthetic testing / time-boxed pilot |
| [2. Persistent multi-agent orchestration](#2-persistent-multi-agent-orchestration) | 15 merged changes; 52 simulated hours reported | Platform-recorded merge history; private test record | Development / simulated validation |
| [3. Enterprise AI controls](#3-enterprise-ai-controls) | 4,500/4,500 synthetic predicate cases; 270 software tests passed in a separate report | Versioned evaluation and test reports | Synthetic engineering foundation |
| [4. Local inference evaluation](#4-local-inference-evaluation) | 94/96 exact structured responses in repeated standard and holdout trials | Recorded real-model benchmark; reviewed private artifact | Bounded model evaluation |
| [5. Autonomous workflow benchmarking](#5-autonomous-workflow-benchmarking) | 500 candidates screened; 29 new accepted results on a bounded rerun | Archived cohort audit and timing report | Discovery experiment |

## 1. Commercial SaaS development

**Problem.** Move a new commercial software workflow toward a usable pilot without allowing a successful development build to imply that real users, data or transactions are ready for release.

**Decision and rationale.** Separate development, isolated hosted testing and commercial activation. Require role and data-access tests, fail-closed release checks, and time-limited pilot access. Treat interface usability and server behavior as separate acceptance dimensions. A faster release would reduce immediate friction but could expose unverified access or data handling.

**Recorded results.**

- Three distinct hosted automation runs finished successfully. Two verified synthetic behavior and restored a locked configuration; a third verified desktop/mobile interactions and a synthetic hosted API before opening a time-limited pilot window.
- The final checkpoint records nine local tests plus browser interaction and hosted checks. The workflow job records confirm the named verification steps succeeded.
- Earlier test failures were retained in the engineering history rather than discarded from the release narrative.

**What this establishes.** A bounded end-to-end release process exercised synthetic behavior in a hosted environment. It demonstrates the distinction between implementation, release evidence and authorization.

**What it does not establish.** Production load capacity, independent security assurance, customer adoption, revenue, or readiness for general commercial activation. No claim is made here about current live deployment status.

**Review evidence available by approval.** Sanitized acceptance criteria, redacted workflow outcomes and selected test summaries. An engineering reviewer should inspect the negative access tests, failure handling and promotion criteria rather than merely count successful workflows.

## 2. Persistent multi-agent orchestration

**Problem.** As asynchronous workflows multiply, completed tasks, retries, delayed source reads and unresolved blockers can become difficult to distinguish. A dashboard that equates activity with successful outcomes will mislead an operator.

**Decision and rationale.** Treat orchestration as an operational reliability problem. Require explicit ownership, observed outcomes, reconciliation, bounded retry behavior and separation of test activity from useful work. Evaluate routine local processing alongside the existing execution path rather than immediately replacing it. Prefer a reversible release over a forced cutover.

**Recorded results.**

- The private development history contained 15 merged changes at review, including measured-outcome accounting, recovery, scheduling and release validation. One further change was open and is excluded from the merged count.
- Merged-change records report a 52-hour simulated operating window, including delayed checks, restart, retry behavior and release rollback. These are simulation records; no independent CI run was established for those particular changes.
- Test activity and useful outcomes were separated in the accounting model. Missing evidence is distinguished from a negative result.

**What this establishes.** The development process treats task execution, evidence freshness, cost accounting and recovery as distinct concerns, and records changes through version-controlled work.

**What it does not establish.** A 52-hour live uptime guarantee, independent approval of every change, installation on every intended machine, sustained cloud-call savings, conversion outcomes or a production SLA.

**Review evidence available by approval.** Redacted change history, a synthetic recovery-test summary and an anonymized operating-scorecard definition. A reviewer should ask how stale evidence, duplicate work, paused jobs and external effects are handled.

## 3. Enterprise AI controls

**Problem.** Build a control-oriented AI-assisted system where missing or inconsistent evidence cannot silently become an approval, and where a test passing on normalized synthetic facts cannot be mistaken for a production integration.

**Decision and rationale.** Separate requirement inventory, deterministic evaluations, source-admission validation and release authorization. Use synthetic data in engineering tests; retain an explicit unknown state when evidence is insufficient. Treat human review and independently trusted approval as separate release gates.

**Recorded results.**

| Metric | Recorded result | Scope |
| --- | ---: | --- |
| Normalized predicate evaluations | 4,500/4,500 passed | Synthetic expected-status cases; 5,100 observations |
| Critical source mappings | 50/50 | Bounded synthetic mappings and unavailable-source probes |
| Software tests | 270 passed | Separate saved automated test report; not additive to predicate evaluations |

A subsequent engineering checkpoint specifically tested that structurally complete but self-asserted evidence did not confer production approval. Production authorization remained blocked. No production-approved controls are claimed.

**What this establishes.** Demonstrable traceability from a requirement to a bounded expected result, negative-path testing and a distinction between evidence completeness and trusted authorization.

**What it does not establish.** Real-world accuracy, legal or regulatory compliance, independent control effectiveness, a production connector, or general model safety. The predicate results are not 4,500 independently evaluated language-model responses.

**Review evidence available by approval.** A sanitized control taxonomy, example expected-versus-observed test summaries, and a release-evidence review extract. A reviewer should ask how source provenance, unknown states and approval authority are independently validated.

## 4. Local inference evaluation

**Problem.** Determine whether a locally executed language model can return exact structured results, without conflating acceptable latency with quality or relying on an attractive demo.

**Decision and rationale.** Use a fixed synthetic task cohort and an explicit exact-match grader. Compare the same model and hardware across an initial and revised response contract, retaining the acceptance criterion. Then extend testing with a separately labeled holdout cohort. Reject incorrect output rather than reporting it as model success.

**Recorded results.**

| Experiment | Exact responses | Median latency | Reported p95 |
| --- | ---: | ---: | ---: |
| Initial 20-case cohort | 4/20 (20%) | 4.36 s | 7.54 s |
| Revised contract, same 20-case cohort | 20/20 (100%) | 5.61 s | 10.10 s |
| Later standard cohort, two trials | 40/40 (100%) | 2.86 s | 4.80 s |
| Later holdout cohort, two trials | 54/56 (96.43%) | 2.20 s | 5.58 s |
| Later combined run | 94/96 (97.92%) | 2.61 s | 5.51 s |

The later run used an actual local model, not a mock. Two repeated failures occurred in the same holdout scenario; they were counted as failures. The archived review checked unsigned artifact checksums, but independent engineer attestation was still outstanding. The first comparison illustrates a quality/latency trade-off; the later run is reported separately and does not establish a controlled latency improvement across releases.

**What this establishes.** A measured narrow capability, an explicit failed-case disposition, and a decision framework for whether local inference merits further qualification.

**What it does not establish.** General model accuracy, privacy protection, safety, capacity, hardware sizing, or independent certification. There are 96 requests, not 96 unique scenarios; the small cohorts and repeated trials limit generalization.

**Review evidence available by approval.** Redacted cohort summaries, grader definition and failure analysis with source artifacts retained privately. A reviewer should ask whether a proposed improvement is tested against a genuinely new holdout cohort and how fallback behavior is scored.

## 5. Autonomous workflow benchmarking

**Problem.** Improve the useful output of an automated evidence-screening workflow without confusing more responses, relaxed acceptance criteria, or a shorter execution window with higher verified productivity.

**Decision and rationale.** Preserve candidate denominators and rejection dispositions. Compare acceptance thresholds explicitly, retain unresolved cases rather than guessing, and separate an execution window from elapsed wall time. Track useful accepted outputs rather than raw retrieval attempts. Commercial targeting, sources and record-level data are withheld.

**Recorded results.**

| Checkpoint | Recorded result |
| --- | ---: |
| Initial candidate screening | 500 candidates |
| Accepted under original strict threshold | 3/500 (0.6%) |
| Previously identified but pending a criterion | 22 |
| Unresolved records screened again | 149 |
| Additional accepted results on rerun | 29/149 (19.5%) |
| Total accepted under revised criteria | 54/500 (10.8%) |
| Measured elapsed rerun time | 218.5 seconds (3.64 minutes) |

The revised criteria changed eligibility, so the move from 3 to 54 is **not** a controlled 18-fold performance improvement. The initial sample was purposive, not random. The rerun's elapsed time includes verification and deduplication; independent hands-on time and actual model or connector cost were not available. Another recorded fresh screening checkpoint accepted 14 of 343 screened candidates under revised criteria. That checkpoint is a separate observation, not proof of sustained throughput or a controlled comparison against the incumbent workflow.

**What this establishes.** An evidence-based approach to measuring acceptance yield, identifying a bottleneck, and revising requirements in a way that can be audited. It demonstrates why apples-to-apples comparisons require fixed criteria, sample frames and time definitions.

**What it does not establish.** Contact deliverability, conversions, market size, statistically representative yield, sustained hourly output, or cost savings. No outreach, production writes or external paid data were part of the bounded rerun.

**Review evidence available by approval.** Aggregated cohort audit, disposition definitions and timing methodology, with record-level data and commercial strategy withheld. A reviewer should request an aligned-denominator experiment before using these observations as a forecast.

## Request a technical review

These summaries are deliberately public documentation, not open-source applications. My role is executive product direction, requirements, decision-making and AI-assisted development; contribution volume is not a claim of sole authorship. A reviewer may request a scoped, confidentiality-appropriate review via an existing professional introduction or a [generic review request](https://github.com/NeatoCo/NeatoCo/issues). Do not include personal or confidential details in a public issue. Any access to underlying artifacts or private repositories requires separate approval.

[Return to the profile overview](README.md)
