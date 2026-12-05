# Run the audit in 5 days

One product surface. Three to five core metrics. No more.

## Day 1 — Scope

Pick one product surface and the 3-5 metrics that drive decisions on it.
Write down the decisions those metrics are supposed to support.
Output: a one-line scope statement and the metric list.

## Day 2 — Collect

Gather what exists: metric definitions, dashboards, catalog entries,
data contracts, retention policies, privacy reviews.

Document what does not exist. Absence is itself a finding and usually the
most valuable one.

Output: a folder with what you found and an explicit list of what is missing.

## Day 3 — Score

Fill the scorecard, criterion by criterion. Ideally with the data lead present.

Rules:
- Score what is written and enforced, not what people know.
- If you hesitate, the answer is one level lower.
- Every score of 2 or below needs a one-line evidence note.

Output: the completed scorecard with the weakest dimension highlighted.

## Day 4 — Trace

Take one core metric and follow it from dashboard to source table.
Time it. Count the people you had to ask.

That elapsed time and that headcount are your lineage score, empirically.
No opinion required.

Output: a written trace of one metric.
  metric -> dashboard -> model -> source table -> origin event

## Day 5 — Brief

Write one page for leadership using templates/exec-brief.md.
Risks first. No jargon. Every risk has an owner and a next step.

Output: a one-page brief you can present in 10 minutes.

## Optional Day 0 — Cover

If you need a mandate before you start, open docs/03-failure-modes.md and
pick the two failure modes that have already happened to your product.
That is your business case.
