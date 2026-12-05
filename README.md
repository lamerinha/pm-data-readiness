# PM Data Readiness

A framework and artifact kit for Product Managers who need to trust their
product data — and prove it is well governed and compliant.

Most PM template repositories give you a PRD and a roadmap.
This one gives you the audit.

## The problem

You inherit a product. The dashboard shows a number.
Nobody can tell you what it means, who owns it, where it comes from,
whether it is fresh, or whether storing it the way you store it is legal.

Then you make a decision on it. Then the number changes and nobody knows why.

## The framework — 6 dimensions, 24 criteria, 5 maturity levels

| # | Dimension | Question it answers |
|---|---|---|
| 1 | Ownership & Accountability | Who is answerable for this data? |
| 2 | Definitions & Semantics | Does "active user" mean one thing? |
| 3 | Quality & Reliability | Can I trust it tomorrow? |
| 4 | Lineage & Discoverability | Where does this number come from? |
| 5 | Privacy & Compliance | Can I defend how we handle this data? |
| 6 | Decision Fitness | Does this data actually support my decision? |

Each criterion is scored 1-5:

- **1 — Ad hoc:** tribal knowledge, no documentation
- **2 — Defined:** written down, not enforced
- **3 — Managed:** monitored, SLAs exist, issues tracked
- **4 — Governed:** enforced by tooling, access controlled, auditable
- **5 — Optimized:** self-serve, proactive, reviewed on a cadence

Score 1-2 on a dimension that feeds a core metric means material risk.
Report it, do not hide it.

## Quick start

1. Download scorecard/pm-data-readiness-scorecard.xlsx
2. Score your product against the 24 criteria (30-45 min, honest scores)
3. Read docs/03-failure-modes.md for the gap you just found
4. Fill templates/exec-brief.md — one page, risks first, no jargon
5. Book 30 minutes with your data lead and walk the scorecard

## Who this is for

- Product Managers who own a metric they cannot fully explain
- New PMs inheriting a product and its data estate
- PMs shipping AI features who need to know if their data is fit for purpose
- Data leads who want PMs to arrive with better questions

## Who this is not for

- Teams with no product analytics at all (instrument first)
- Anyone looking for a vendor evaluation matrix

## Artifacts

| File | Use when |
|---|---|
| templates/metric-contract.md | A metric is contested or redefined |
| templates/data-contract.yaml | You need an agreement with the producing team |
| templates/event-tracking-spec.md | Instrumenting a new feature |
| templates/dataset-catalog-entry.md | Registering an asset |
| templates/privacy-review.md | Launching anything that touches personal data |
| templates/retention-policy.md | Defining how long data lives |
| templates/exec-brief.md | Presenting findings to leadership |

## How to run the audit

See docs/01-run-the-audit.md for a 5-day runbook and
docs/02-scoring-rubric.md for the scoring rules.

## Related work

This repository does not replace the standards below. It translates them
into questions a Product Manager can answer on a Tuesday.

- Snowflake-Labs/ai-ready-data — open framework with 6 factors and 62
  measurable requirements for AI-ready data, aimed at data teams.
- Open Data Contract Standard (ODCS), maintained by Bitol under the Linux
  Foundation — the vendor-neutral standard for data contracts.
  The data-contract.yaml template here is an ODCS-aligned subset.
- datacontract/datacontract-cli — CLI to lint and test ODCS contracts in CI.
- deanpeters/Product-Manager-Skills — broad PM frameworks, useful before
  you get to the data question.

## Contributing

Criteria, failure modes and templates are all opinionated.
If you disagree with one, open an issue with the case behind it.
Real audit findings, anonymized, are the most valuable contribution.

## License

MIT
