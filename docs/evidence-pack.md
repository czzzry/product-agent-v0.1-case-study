# Sanitized Evidence Pack

This document makes the case study's control model inspectable without publishing the private service, credentials, webhook payloads, or internal infrastructure.

All identifiers and payloads below are synthetic examples that preserve the validated contract shape.

## Versioned Brief Record

```json
{
  "brief_id": "brief_example_001",
  "version": 3,
  "content_hash": "sha256:example-content-hash",
  "status": "pending_approval",
  "request_id": "linear_event_example_123",
  "created_at": "2026-06-01T12:00:00Z"
}
```

The version and hash make approval refer to exact stored content rather than a mutable issue body or the agent's latest response.

## Approval Decision Table

| Condition | Expected result | Model call allowed? | State mutation allowed? |
| --- | --- | ---: | ---: |
| Authenticated Founder approves current version and matching hash | Record approval | No | Yes, exactly once |
| Version is stale | Reject with stale-version reason | No | No |
| Content hash differs | Reject with content-mismatch reason | No | No |
| Actor lacks approval authority | Reject with unauthorized-actor reason | No | No |
| Duplicate delivery of an accepted approval event | Return prior terminal result | No | No duplicate write |

## Immutable Approval Record

```json
{
  "approval_id": "approval_example_001",
  "brief_id": "brief_example_001",
  "brief_version": 3,
  "approved_content_hash": "sha256:example-content-hash",
  "approved_by": "founder_example",
  "source_event_id": "linear_event_example_456",
  "approved_at": "2026-06-01T12:05:00Z"
}
```

## Smoke-Test Assertions

The controlled live-shaped validation asserted that an accepted approval:

1. created exactly one immutable approval record;
2. changed only the matching brief version to `approved`;
3. made no OpenAI request;
4. created no new brief version;
5. emitted a terminal response for the webhook delivery; and
6. did not start implementation work.

## What This Evidence Does Not Prove

- production scale or availability
- resistance to every webhook replay or storage failure
- security of the unpublished deployment environment
- correctness of any future BuilderAgent or implementation workflow

The evidence supports the narrow claim in this case study: deterministic authority checks can prevent a model-driven product workflow from treating its own output as approval.
