# The Product Data Readiness Framework

## Design principle

Product data readiness is not a data engineering problem.
It is the question of whether a decision-maker can act on a number with
confidence, and defend how that number came to exist.

So the framework scores six things a PM can actually influence.

## 1. Ownership & Accountability

Without a named owner, every definition is a negotiation and every incident
is an orphan.

- 1.1 Every product-critical data asset has a named business owner.
- 1.2 A designated data steward handles quality and definition questions.
- 1.3 Ownership is recorded in a catalog, not only in chat history.
- 1.4 The escalation path for data incidents is documented and known.

## 2. Definitions & Semantics

Most data quality issues are definition disagreements wearing a costume.

- 2.1 Core metrics have a single written definition, with formula and edge cases.
- 2.2 Definitions live in a versioned, searchable location.
- 2.3 Source of truth is declared per metric: one number, one owner.
- 2.4 Ambiguous terms (active user, session, churn) are explicitly resolved.

## 3. Quality & Reliability

Trust is a function of freshness and predictability, not perfection.

- 3.1 Freshness SLAs are defined per data asset.
- 3.2 Automated monitors alert on volume, null, duplicate and schema anomalies.
- 3.3 Known quality issues are logged with severity and owner.
- 3.4 Backfills and late-arriving data are handled deliberately.

## 4. Lineage & Discoverability

If you cannot trace it, you cannot defend it.

- 4.1 Each metric can be traced from dashboard to model to source table.
- 4.2 Datasets are searchable in a catalog with description and owner.
- 4.3 Downstream impact of a schema change is known before shipping.
- 4.4 Non-technical stakeholders can self-serve without asking an analyst.

## 5. Privacy & Compliance

Regulatory exposure is usually created by a PM in a sprint, not by legal.

- 5.1 Data fields are classified: public, internal, confidential, PII or sensitive.
- 5.2 Lawful basis or consent is documented per processing purpose.
- 5.3 Retention and deletion rules are defined and enforced.
- 5.4 Data subject requests (access, deletion) have a tested path.

## 6. Decision Fitness

The most under-audited dimension. Data can be clean, governed, compliant and
still not answer your question.

- 6.1 Instrumentation covers the events the decision actually needs.
- 6.2 Sample size and statistical power are considered before experiments.
- 6.3 Known coverage gaps and biases (device, geography, cohort) are documented.
- 6.4 Each dashboard answers a specific, named question.

## Scoring

Each criterion is scored 1-5. Each dimension is the mean of its criteria.

Suggested weights:

| Dimension | Weight |
|---|---|
| Ownership & Accountability | 15% |
| Definitions & Semantics | 20% |
| Quality & Reliability | 20% |
| Lineage & Discoverability | 15% |
| Privacy & Compliance | 15% |
| Decision Fitness | 15% |

| Band | Reading |
|---|---|
| 4.0 - 5.0 | Act with confidence; invest in optimization |
| 3.0 - 3.9 | Usable; fix the weakest dimension before scaling |
| 2.0 - 2.9 | Directional only; do not use for commitments |
| 1.0 - 1.9 | Not decision-grade; escalate |

## A note on honesty

A high score is not the goal. A true score is.
An audit that reports 4.5 everywhere has produced no information.
