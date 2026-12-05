# Event Spec: <event_name>

**Owner:** <PM>
**Implemented by:** <team>
**Status:** planned | in development | tested | live | deprecated
**Version:** 1.0

## One sentence

Emitted when <exact trigger>, excluding <exclusions>.

Bad: "Tracks connections."
Good: "Emitted when the first valid connection completes, excluding internal test accounts."

## Business purpose

The decision or KPI this event supports. If none, delete the event.

## Trigger

- Client or server side:
- Fires on: success response / confirmation view / data-layer event
- Preconditions:
- Does NOT fire when:

## Properties

| Name | Type | Required | Description | Example |
|---|---|---|---|---|
| event_id | string | yes | Idempotency key | uuid |
| user_id | string | yes | Anonymized id | u_123 |
| occurred_at | timestamp | yes | UTC event time | 2026-01-01T10:00:00Z |

## Identity

- Distinct id:
- Anonymous id before login:
- Stitching rule across devices:

## Privacy

- Contains personal data: yes / no
- Classification:
- Purpose:
- Retention:

## QA

| Check | Expected | Evidence |
|---|---|---|
| Event fires on happy path | 1 event | |
| Event does not fire on error path | 0 events | |
| No duplicate on retry | 1 event | |
| Properties populated | 100% required | |
| Tested in production | yes / no | |

## Downstream

- Dashboards:
- Models:
- Metrics:

## Change history

| Date | Version | Change |
|---|---|---|
