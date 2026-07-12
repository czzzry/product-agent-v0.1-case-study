# ProductAgent MVP v0.1

ProductAgent MVP v0.1 is a small AI-native workflow experiment built inside Linear. The goal was not to ship a generic chatbot. The goal was to prove a safer product-development loop: idea → product critique → versioned Product Brief → authenticated Founder approval → no implementation unless approved.

This repo is a sanitized case study, not the private implementation repo. It summarizes the architecture, the live smoke validation, and the product lesson that mattered most: useful AI agents need deterministic authority boundaries, not just prompts.

> **Repository type:** documentation-only case study. There is no runnable service or public implementation in this repository.

## What I built

- A custom ProductAgent running inside Linear
- Versioned Product Briefs with stable content hashes
- Immutable approval records for exact brief versions
- Request provenance so I can trace what triggered each output
- Webhook retry and idempotency handling
- Deterministic approval gates before any model-driven path

## How it works

Linear sends ProductAgent a webhook. ProductAgent decides whether the event is a product request, an approval attempt, or something else. Product Brief creation can use a model when needed, but approval handling is deterministic and exact: the Founder must approve the specific version, the content hash must match, and the system must record the approval before anything else happens.

```mermaid
flowchart LR
    A[Linear webhook] --> B{Event type}
    B -->|Product request| C[Draft versioned brief]
    C --> D[Store content hash and provenance]
    B -->|Approval attempt| E[Deterministic approval checks]
    E --> F{Founder, version, and hash match?}
    F -->|No| G[Reject with terminal reason]
    F -->|Yes| H[Write immutable approval record]
    H --> I[Mark exact brief version approved]
```

## Live validation

I ran a live smoke test on a disposable brief and verified that ProductAgent:

- accepted a live-shaped approval command
- recorded exactly one immutable approval event
- marked the brief as approved
- did not call OpenAI during approval
- did not create a new brief version
- did not begin implementation
- emitted a terminal approval response

## Key lessons

The biggest lesson was that useful AI agents are systems, not prompts. If the surrounding workflow does not enforce authority boundaries, the agent can drift, stall, or turn its own output into de facto authorization.

Webhook provenance, retries, idempotency, and terminal responses turned out to be core product features, not plumbing details.

## What is intentionally not built yet

- Gmail integration
- autonomous email sending or deletion
- BuilderAgent implementation work
- public publication of the private repository
- broad product planning beyond the approved workflow

## What comes next

The next project is an Email Agent vertical slice built with a Pocock-style workflow: small tracer-bullet issues, clear acceptance criteria, deterministic gates, and live validation before expanding scope.

## Documentation

- [Case study details](docs/product-agent-v0.1.md)
- [Sanitized evidence pack](docs/evidence-pack.md)

## License

The original case-study text and diagrams are licensed under [CC BY 4.0](LICENSE).
