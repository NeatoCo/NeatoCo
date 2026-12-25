# Technology due diligence | NeatoCo

Executive-led assessment framework for technology-enabled acquisitions and platform investments. The purpose is to turn an operating thesis into specific technical questions, evidence requirements, bounded remediation decisions and an executable integration plan.

[Technology integration](TECHNOLOGY-INTEGRATION.md) | [Engineering case studies](CASE-STUDIES.md) | [Measurement standards](MEASUREMENT-STANDARDS.md)

## Executive direction and historical evidence

In prior executive operating roles, my responsibility was to direct the scope of technology and operational diligence, define the questions and deliverables, challenge conclusions, and direct the resulting integration work with management teams and specialist advisers. The specialists conducted technical inspections and produced their own findings; executive direction is not a claim of personally conducting every inspection or authoring every report.

Historical records reviewed include engagement scopes, interim status reporting, final third-party technology and operational diligence reports, acquisition assessment requests and integration planning records. These substantiate formal diligence and planning with executive involvement. They do not, by themselves, verify that every recommendation was implemented, that predicted synergies were realized, or that every remediation passed independent testing. The framework below is an original, generalized presentation of the operating approach, not a reproduction of a deal report, consultant's template or specific company's findings.

## 1. Define the thesis and evidence before the review

Start with the business model, customer obligations, expected scale, value creation priorities and integration perimeter. Review technology and operations together before closing where the diligence scope, legal permissions and available evidence permit. Process mapping is pre-work: understand the current workflow, data and process owners, controls, handoffs, systems of record, cost drivers and exceptions before making a Day-one plan. Flag gaps instead of inventing a complete map.

| Workstream | Review questions | Evidence expected |
| --- | --- | --- |
| Product and commercial fit | Does the product support the promised customer outcomes? Where are feature gaps and bespoke commitments? | Roadmap, customer commitments, feature inventory, representative workflows and support data. |
| Architecture and APIs | What are the system boundaries, dependencies, tenancy and integration constraints? Where are the bottlenecks and single points of failure? | Context and component diagrams, deployment topology, data and interface contracts, versioned architectural decisions. |
| Scalability and performance | Can the system support anticipated workload without unacceptable latency, error rates, reliability or cost? | Representative load profile, baseline utilization, latency percentiles, error rates, capacity and bottleneck tests. |
| Software engineering and technical debt | Is delivery repeatable? Can the codebase be maintained and safely changed? | Source and release history, CI/CD evidence, automated and manual test results, failure/rollback history, debt inventory and ownership. |
| Cybersecurity and access | Are permissions bounded, privileged access reviewed, vulnerabilities managed and incidents detectable? | Access model and review evidence, software/dependency inventory and vulnerability triage, audit events, incident response and remediation records. |
| Infrastructure and resilience | Can services recover within agreed business tolerance? What is the hosting and operational burden? | Service dependencies, observability, backup and restore tests, recovery-time and recovery-point objectives and actual recovery evidence. |
| Data, reporting and AI | Which systems own data? How is lineage, consistency, access and analytical quality established? If AI is used, how is quality and cost evaluated? | Data inventory and lineage, reconciliation checks, reporting definitions; where applicable, representative evaluations, failure modes, data boundaries, fallback and cost per accepted outcome. |
| Technology organization | Can the team operate, evolve and support the platform? Is knowledge concentrated? | Role coverage, support/on-call ownership, runbooks, onboarding and knowledge transfer, delivery capacity and succession risks. |
| Intellectual property and dependencies | Are software and required third-party rights owned or licensed appropriately, including integration and transfer constraints? | Software bill of materials, dependency licenses, relevant agreements and ownership documentation; legal review for rights and transfer restrictions. |
| Technology economics | What is the fully loaded cost to maintain, remediate and scale? Which changes are necessary vs discretionary? | Actual costs, hosting and vendor charges, engineering capacity, maintenance backlog, investment scenarios and assumptions. |
| Operational alignment and integration | How do customer delivery, service, sales, finance and support workflows depend on systems and people? | Pre-close process maps, control and handoff inventory, business metric baselines, exceptions, dependencies and proposed integration disposition. |

Evidence is scoped and permissioned: prefer read-only inspection, representative non-sensitive or synthetic data, and isolated validation environments. Use independent specialists where security, legal, financial or architectural assurance is required. A demo, a management assertion or a successful build is not sufficient assurance on its own.

## 2. Score findings without hiding uncertainty

Separate **severity** (critical, material, optimization) from **evidence status** (observed, partial, unknown). Unknown is not green. Critical issues affecting continuity, security, essential rights or data integrity require explicit disposition and owner before the relevant release or transition gate. Material issues need a funded plan and acceptance criteria. Optimization can be scheduled only after the operating baseline is understood.

Every finding should contain: affected capability; evidence and its revision or date (private); business consequence; likelihood and impact with uncertainty; proposed intervention and alternatives; cost, effort and dependencies; responsible owner; objective acceptance evidence; residual risk; and decision status. Do not average away a critical issue or conflate a proposed remediation with a closed finding.

### Illustrative review card (synthetic; no historical finding)

| Field | Example |
| --- | --- |
| Review question | Can an illustrative generic service recover within the agreed business tolerance? |
| Evidence status | Unknown: backup configuration is described, but a restore result has not been observed in this fictional scenario. |
| Business consequence | Service interruption or inconsistent data following failure. |
| Proposed validation | Restore synthetic data into an isolated environment. Compare expected and observed record counts, integrity and elapsed recovery time against approved requirements. |
| Gate | Do not mark recoverability validated until the restore result, recovery duration and recovery-point evidence are reviewed by the responsible owners. |
| Decision | No claim of failed or successful recovery is made without the test; assess the business exposure and plan accordingly. |

## 3. Turn findings into an executive decision package

Require an executive risk summary, current-state system and operating process map, prioritized technical-debt and control register, capacity and technology cost baseline, future-state architecture options, build-versus-buy/retain comparison, technology organization plan, and pre-close integration plan. Compare alternatives against customer continuity, security, quality, interoperability, delivery effort, total cost, change risk and the operating thesis. Document the recommended direction and rejected alternatives, material assumptions and evidence gaps. Distinguish estimates from actuals.

For a technical reviewer, the useful artifact is a traceable decision: requirement -> evidence -> finding -> alternative -> acceptance criterion -> accountable owner -> disposition. Engineering should be able to challenge the conclusion, reproduce the permitted validation and state what would change the decision. A sponsor should be able to see the business exposure, dependencies, investment requirements and value-creation hypothesis without confusing them with realized returns.

## 4. Evidence of the current engineering approach

The [public engineering cases](CASE-STUDIES.md) illustrate the same discipline in a different context: isolated hosted workflow checks, synthetic control evaluations, bounded local inference benchmarks and measured workflow tests. These are development records, not retrospective diligence results or proof of current production capacity. The [measurement standards](MEASUREMENT-STANDARDS.md) define attribution, comparable denominators, operating costs and financial reconciliation.

A scoped review may be requested through an existing professional introduction or a [generic review request](https://github.com/NeatoCo/NeatoCo/issues). Any sharing requires separate approval, appropriate rights and redaction. No former employer, customer, transaction, adviser, technical finding, private system detail or confidential report is identified here.

[Return to profile](README.md) | [Technology integration](TECHNOLOGY-INTEGRATION.md)
