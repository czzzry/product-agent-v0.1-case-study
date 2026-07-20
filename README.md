# ProductAgent v0.1 Case Study

> This was an early exploration of human approval boundaries for AI-assisted product work.
> The current, runnable project is [Product Decision Compiler](https://github.com/czzzry/product-decision-compiler).

ProductAgent tested one narrow idea inside Linear: an AI assistant could draft a versioned product brief, but it could not treat its own recommendation as permission to build.
Approval had to come from the founder, refer to one exact version, and pass deterministic checks before the workflow could move forward.

This repository is a documentation-only snapshot of that early work.
It remains public because the authority model, webhook lessons, and validation evidence are useful context for the later Product Decision Compiler.
It does not contain the private service or a runnable application.

## What The Experiment Established

- Product recommendations and approved requirements must remain separate states.
- Approval should bind to an exact version and content hash.
- Request provenance, retries, and idempotency are product behavior, not implementation trivia.
- Model output should never be allowed to authorize its own next action.
- Live validation should prove both what happened and what deliberately did not happen.

```mermaid
flowchart LR
    A[Linear request] --> B[Draft versioned brief]
    B --> C[Founder reviews exact version]
    C --> D{Identity, version, and hash match?}
    D -->|No| E[Stop with a clear reason]
    D -->|Yes| F[Record immutable approval]
```

## Continue With The Current Project

[Product Decision Compiler](https://github.com/czzzry/product-decision-compiler) turns this authority model into a runnable, read-only decision layer for Linear and GitHub work.
Its [interactive evidence review](https://czzzry.github.io/product-decision-compiler/) can be explored without accounts, credentials, or private data.

## Historical Documentation

- [Case study details](docs/product-agent-v0.1.md)
- [Sanitized evidence pack](docs/evidence-pack.md)

## License

The original case-study text and diagrams are licensed under [CC BY 4.0](LICENSE).
