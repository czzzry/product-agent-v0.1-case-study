# ProductAgent MVP v0.1 Case Study

## Summary

ProductAgent MVP v0.1 is a custom AI product-workflow agent built inside Linear. It helped me explore a safer way to move from idea to approved scope: idea → product critique → versioned Product Brief → authenticated Founder approval → no implementation unless approved.

The project was not about replacing product judgment. It was about proving that an AI agent can be useful without becoming an authority leak.

## Problem explored

I wanted to test whether an AI agent could support product work without blurring the line between advice and authorization. The hard part was not generating a response. It was building the control system around the response so the agent could not accidentally approve itself, drift into implementation, or treat stale context as permission.

## What I built

- A custom ProductAgent running inside Linear
- Versioned Product Briefs with stable content hashes
- Authenticated Founder approval for exact brief versions
- Immutable approval records
- Request provenance so each brief can be traced back to the triggering input
- Webhook retries and idempotency so duplicate deliveries do not duplicate work
- Deterministic approval gates before any model-driven path

## Architecture, in plain English

Linear sends ProductAgent a webhook. ProductAgent decides what kind of event it is. If it is a product request, it can draft or reuse a versioned Product Brief. If it is an approval attempt, it goes through deterministic checks first: exact version, exact Founder, current approval state, and matching stored content hash. Only then does it record the approval and emit a terminal response.

That means the model is only one part of the system. The workflow around the model is what makes the agent safe enough to use.

## Live validation

I ran a controlled live smoke test on a disposable brief and verified that ProductAgent:

- accepted a live-shaped approval command
- created exactly one immutable approval record
- marked the brief approved
- did not call OpenAI during approval
- did not create a new brief version
- emitted a terminal approval response
- did not begin implementation

## Key technical lessons

The main lesson was that useful AI agents are systems, not prompts. Prompting matters, but it is not enough on its own.

I also learned that provenance, idempotency, and explicit terminal responses are not “nice to have” reliability details. They are part of the product experience and part of the safety boundary.

## Safety and authority boundaries

ProductAgent is intentionally bounded by the Founder’s authority. It does not approve its own output, does not commission implementation on its own, and does not treat model output as permission. The approval path is deterministic and exact because the system must respect the difference between advice and decision-making.

## What is intentionally not built yet

- Gmail integration
- autonomous email sending or deletion
- BuilderAgent implementation work
- broad product planning beyond the approved workflow
- public publication of the private implementation repository

## What comes next

The next project is an Email Agent vertical slice using a Pocock-style workflow. I want the next step to stay small, tracer-bullet sized, and fully grounded in live validation before anything expands.

