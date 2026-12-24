# Measurement standards | NeatoCo

A practical standard for evaluating enterprise-value claims in executive-led, AI-assisted software and operating initiatives. The goal is to make results reviewable without publishing confidential business data or mistaking technical activity for economic value.

[Enterprise value creation](ENTERPRISE-VALUE.md) | [Engineering case studies](CASE-STUDIES.md)

## 1. Evidence classification and claims

| Classification | Minimum evidence | Allowed language |
| --- | --- | --- |
| Not measured | A defined outcome or intended benefit, without an observation. | Hypothesis; not measured. |
| Modeled | Explicit assumptions, calculation, baseline, sensitivity and full costs. | Scenario or modeled impact; not actuals. |
| Validated | Repeatable or traceable bounded test or benchmark, with scope, denominators, failures and acceptance criteria. | Observed in this test; not a production or financial result. |
| Historical reported | Contemporaneous company, investor or other credible records with the exact metric scope reviewed. | Source-reported company-level result; disclose if unaudited and avoid sole attribution. |
| Realized | Actual operating or financial records for a defined period, reconciled against a comparable baseline and attributable intervention. | Realized incremental result within stated period; identify approved reconciliation and limitations. |

Independent verification is a separate attribute, not implied by any classification. A source reviewed for consistency is not an audit, a signed attestation or confirmation of an individual contribution. Historical outcome claims may be described in coarse terms when exact values or combinations would identify a business. A private, permitted reviewer should be able to inspect the supporting source or understand why it cannot be shared.

## 2. Operating and financial metric dictionary

| Measure | Definition | Mandatory boundary |
| --- | --- | --- |
| Incremental revenue | Actual recognized revenue under the intervention less the defensible comparable baseline. | Bookings, pipeline, offers, site traffic and ARR run rate are not recognized revenue. Separate acquired revenue, pricing, volume, mix and timing where material. |
| Incremental gross profit | Incremental recognized revenue less incremental direct delivery costs. | Include transaction, service and other attributable costs consistently with the accounting policy. |
| EBITDA impact | Incremental gross profit plus evidenced operating expense reductions less incremental operating expenses, reconciled to reported EBITDA or clearly defined adjustments. | Separate one-time costs, recurring costs, pro forma assumptions, acquisition effects and run-rate projections; no double-counting. EBITDA is not free cash flow. |
| Cash impact | Incremental actual cash receipts less incremental operating cash payments, capital investment and other relevant cash outflows over the stated period. Reconcile working capital separately without double-counting cash movements. | Use actual cash records; do not equate earnings, annualized potential or hours released to cash. |
| Revenue retention | Gross retention: beginning recurring revenue less churn and contraction, divided by beginning recurring revenue. Net retention also includes expansion from that same starting cohort. | Exclude new-logo revenue; fix cohort, currency, periods and product definitions. |
| Gross margin | Gross profit divided by recognized revenue. | Use comparable cost classification and periods; distinguish percentage-point margin change from relative change. |
| Useful throughput | Unique accepted outcomes divided by elapsed operating time. | Fix acceptance criteria and candidate frame; include retries, waits, verification and rework. Report active time separately. |
| Cost per useful outcome | Total attributable operating cost divided by unique accepted outputs. | Include vendor and model charges, allocated infrastructure, operator review, monitoring, failure and rework costs; disclose allocation and exclusions. |
| Time released | Difference in observed human handling time for matched work, adjusted for review and rework. | Capacity is not cash savings unless spending actually changed or redeployment is evidenced. Do not also count the same benefit as reduced cost and incremental profit. |
| Control effectiveness | Production control outcomes against an appropriate independent reference, including false positives, false negatives and unknowns. | Synthetic predicate passes, model outputs and software tests are different denominators. Never infer compliance, prevented loss or incidence without supporting evidence. |
| Acquisition synergies | Realized incremental expense or gross-profit benefit against a documented combined standalone baseline, net of recurring incremental costs. | Separate acquired contribution, organic improvement, integration cost, one-time changes and projected synergies. Confirm with actuals; closing alone is not proof. |

Measure cost and outcomes in the same period and scope. An operating metric can be a useful leading indicator without being a financial result.

## 3. Comparison protocol

- **Before testing:** record the baseline population, start and end of the measurement window, eligible units, acceptance criteria, metric definitions, intended comparison and decision threshold. If there is no suitable comparator, label the work exploratory.
- **Comparability:** match workload, task complexity, hardware or service tier where relevant, quality threshold, input availability, and time/cost definition. Distinguish changes in the process from changes in the eligibility rules. Stratify when differences materially affect results.
- **Sampling:** report sampled and eligible units, accepted and rejected units, unresolved cases, duplicates, repeated trials and the reason for exclusions. Identify whether selection was purposive, random or otherwise. Do not present repeated requests as independent unique scenarios.
- **Time:** elapsed time is wall-clock start to completion, including waiting and orchestration; active time is measured hands-on or execution duration with a stated definition. Do not estimate missing active time from elapsed time.
- **Quality:** predefine the grader and threshold, retain failures, track the disposition of unknowns, use negative-path tests and holdout cases where appropriate. Distinguish exact-match task accuracy from real-world performance.
- **Causality:** favor matched cohorts, controlled comparisons or other justified counterfactuals. Account for seasonality, acquisition perimeter, volume, mix, pricing, policy changes and simultaneous initiatives. Without a credible comparator, report observed change rather than attributable uplift.
- **Sustainability:** do not extrapolate a short benchmark into daily or annual production output. Validate ongoing adoption, variability, support burden, reliability, and unit economics under representative conditions before scaling.

## 4. Value reconciliation and decision gates

An accountable operating review should show the baseline, observed volume and quality, gross benefit (if measured), incremental operating cost, one-time implementation and integration cost, net impact, and any unreconciled items. Keep the distinction between recurring run rate and period-to-date actuals explicit. Record the decision owner, measurement owner, source and date of review privately.

For a build-versus-buy or automation decision, compare each available option on the same workload and acceptance standard. Include implementation time, ongoing fees, maintenance, hardware utilization, migration friction, security and rollback costs. Model assumptions separately from actual invoices, payroll and financial records. Use a sensitivity range when assumptions could materially change the decision. A positive model is a reason to test, not proof of realized savings.

Promotion gates:

1. **Technical validation:** successful and failed cases, access boundaries, reliability and rollback evidence are reviewed.
2. **Limited operating validation:** authorized deployment, actual adoption, representative matched outcomes and fully loaded cost are measured.
3. **Finance reconciliation:** incremental results are verified against financial records with appropriate business/finance ownership; attribution and non-recurring items are reviewed.
4. **Scale decision:** consider sustained performance, capacity, concentration and operational risk; scope expansion requires explicit authorization. Pause or revise if evidence fails the gate.

## 5. Worked examples from the published evidence

| Observed result | Defensible claim | Claim not supported |
| --- | --- | --- |
| 500 candidates screened; 29 additional accepted on a 149-unit rerun | 29/149 (19.5%) of that bounded rerun met revised criteria. | An 18-fold productivity increase; qualification thresholds changed. No measured recurring cost reduction. |
| 94/96 exact responses in repeated standard and holdout trials | 97.9% exact-match performance for the combined bounded run; two failed requests. | General language model accuracy, production capacity, or local-infrastructure savings. |
| 4,500/4,500 synthetic predicate cases; 270 passing software tests in a separate report | Reviewed reports show those distinct test populations passed. | Validated production controls, compliance, prevented financial loss, or 4,770 model evaluations. |
| Three successful isolated hosted workflow runs | Bounded test completion recorded by the platform. | Commercial adoption, recurring revenue or profit. |
| Historical investor-reported earnings growth | Historical company-level outcome, summarized at a coarse level. | Individual causation, audited margin improvement, deal valuation, investor returns or current AI-generated earnings. |

See the [engineering case studies](CASE-STUDIES.md) for the recorded limitations. These examples illustrate measurement discipline; they are not additional observed results and must not be summed.

## 6. Minimum private evidence record

For each claim, retain these fields in an appropriately access-controlled location. This is a generic schema, not a published operating record:

| Field | Required content |
| --- | --- |
| Claim | Plain-language statement and evidence classification. |
| Unit and comparison | Population, denominator, baseline, treatment, acceptance rule and measurement window. |
| Observations | Numerator, failures, unresolved entries, repeats, exclusions, costs and uncertainty. |
| Provenance | Source revision or run identifier, original data owner, retrieval and review dates; identifiers stay private. |
| Attribution | Comparison method, material confounders, role of team and partners, and independent review status. |
| Financial reconciliation | Ledger or billing tie-out, cost allocation and finance owner where applicable; otherwise explicitly not established. |
| Disclosure approval | Rights to share, permitted audience and approved redactions; no automatic access. |

Use this standard for future claims. It does not assert that every historical artifact has all fields or that an independent auditor has reviewed it.

## 7. Public disclosure rules

- No company, product, individual, customer, sponsor, geography, source identifier, account identifier, or private repository name. No proprietary source code, strategy, customer data, financial statements, internal contracts or credentials.
- Omit exact historical values, deal counts and dates, distinctive combinations, raw excerpts and source URLs that could enable re-identification. Broad public-source outcomes or authorized non-identifying aggregates may be used after reviewing disclosure risk. Do not publish metrics drawn solely from confidential historical records.
- No false precision: do not derive a hidden actual by indexing multiple disclosed data points; suppress small or identifying cohorts when necessary. Round conservatively; never round a result upward into a stronger claim.
- Preserve result limitations even when anonymizing. If redaction prevents meaningful corroboration, downgrade the claim or omit it. A private review is permission-gated and does not mean unrestricted access, disclosure of a former employer's material, or release of any intellectual property.
- Sanitize Markdown, hyperlinks, commit messages and public author metadata; confirm application repositories remain private. Anonymity reduces exposure but no public disclosure is guaranteed immune to re-identification.

Benchmark and reporting rules apply to current initiatives and future releases. They are not a representation of audited finance procedures at any former business.

[Return to profile](README.md) | [Enterprise value creation](ENTERPRISE-VALUE.md)
