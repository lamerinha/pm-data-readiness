# 12 failure modes

The patterns below repeat across companies, team sizes and industries.
If you found a low score, one of these is usually the cause.

## 1. The wandering metric

Symptom: the same metric shows different values in two dashboards.
Cause: two definitions, no declared source of truth.
Fix: one metric contract, one owner, one canonical number; other dashboards point to it.

## 2. The orphan number

Symptom: nobody knows who to ask when a dashboard breaks.
Cause: ownership never assigned, or assigned to a person who left.
Fix: owner recorded in the catalog, reviewed quarterly.

## 3. Silent schema drift

Symptom: a column changes type and a funnel quietly goes to zero.
Cause: no contract with the producing team and no downstream impact check.
Fix: data contract plus a required review step for breaking changes.

## 4. The ghost event

Symptom: an event fires, but not when the spec says it should.
Cause: tracking implemented from a description, not a tested spec.
Fix: event spec with trigger condition, exclusions, and a QA case per event.

## 5. Denominator denial

Symptom: conversion rate looks great because the denominator shrank.
Cause: eligibility rules undefined; test and internal accounts included.
Fix: write the eligible population into the metric contract.

## 6. Duplicate humility

Symptom: revenue or signups are 3-8 percent too high.
Cause: retries, webhooks and client-side double sends, with no idempotency key.
Fix: dedupe key declared in the contract and tested.

## 7. Stale silence

Symptom: the pipeline stopped three days ago and nobody noticed.
Cause: no freshness SLA and no monitor.
Fix: freshness SLA per asset plus an alert with a named owner.

## 8. Compliance by assumption

Symptom: a new field with personal data ships with no review.
Cause: privacy review not in the definition of done.
Fix: privacy review as a required step in the launch checklist.

## 9. Retention by default

Symptom: data from 2019 still sits in the warehouse.
Cause: retention described in a policy but never implemented.
Fix: retention period set per dataset, enforced in the pipeline, tested once.

## 10. The deletion that does not delete

Symptom: a user requests deletion; the app deletes, the warehouse does not.
Cause: no propagation map.
Fix: list every store the data reaches; test the path end to end.

## 11. Dashboard theatre

Symptom: 40 dashboards, three used.
Cause: dashboards built for visibility, not for a decision.
Fix: every dashboard names the question it answers and the person who acts on it.

## 12. The confident small sample

Symptom: an experiment is called after two days with 200 users.
Cause: no power calculation before launch.
Fix: minimum detectable effect and sample size agreed before the test starts.

## Boss mode

If more than four of these are present, the problem is not the metrics.
It is the absence of a data operating model. Escalate with that framing.
