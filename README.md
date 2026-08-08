# Star Citizen LLM Frontend

This repository is reserved for the Ask The Verse frontend.

The frontend will be a Next.js and TypeScript application served on the same
public origin as the Go API. Next.js is intentionally **not initialized yet**,
so this README is currently the only project file.

## Planned Responsibilities

- Anonymous multi-turn chat and durable history.
- Resumable SSE answer streaming.
- English and Chinese localization.
- Inline claim citations and an accessible evidence drawer.
- Typed result cards with a generic fallback renderer.
- WCAG 2.2 AA interaction and presentation.
- Deterministic evaluation of the restricted manufacturing formula AST.

The frontend must consume versioned `/api/v1` and generated contract types. It
must not depend on provider-specific plugin payloads or execute code supplied
by a plugin.

Before initializing the application, review the
[UI contract](https://github.com/Ask-The-Verse/Ask-The-Verse/blob/main/docs/ui-contract.md)
and [API contract](https://github.com/Ask-The-Verse/Ask-The-Verse/blob/main/docs/api.md).

The Go service is maintained in the
[backend repository](https://github.com/Ask-The-Verse/Ask-The-Verse-Backend).
