# Initial Repository Review

## Context
All four repositories are **test projects created for learning purposes**. They must not be judged as production products, nor used alone to infer the author's overall professional level.

This was a preliminary static review of accessible files and structure. No code was executed and no repositories were modified. Findings should be verified before being treated as definitive defects.

## Sistema-de-rutas-IA
- Python, NetworkX, Dijkstra, explicit rules, and visualization.
- Learning value: graph modeling, search, and constraints.
- Opportunities: model directionality where relevant, validate stations, separate visualization from business logic, and add route and edge-case tests.
- This is an algorithmic project, not generative AI.

## go-server-clean-arq
- Go, Chi, PostgreSQL, Goose, `database/sql`, `internal`, and `cmd`.
- Learning value: backend structure, storage interfaces, and persistence.
- Observed opportunities: review user-creation SQL, remove hardcoded values, add graceful shutdown and tests, improve configuration and error handling.
- A `.env` file was observed in the repository. Its values were not inspected. Rotate credentials only if it contains valid secrets that were actually exposed.

## homemade-copilot
- Gemini CLI client, helper functions, and a calculator with tests.
- Learning value: LLM integration and first steps toward tools.
- Opportunities: tool-calling loop, argument validation, permissions, limits, traceability, assertion-based tests, and evaluation.
- Path validation using `startswith` was observed; this is not a robust directory-containment check. Study canonical paths, `commonpath`, and symlinks.

## credit-source-proyect
- NestJS, Next.js, PostgreSQL, Redis, BullMQ, WebSockets, JWT, and Strategy/Factory patterns.
- Learning value: modular architecture, integration, events, and asynchronous processing.
- Observed opportunities: role assignment during registration, owner-scoped application listing, default encryption keys, DTO validation, worker lifecycle, DB/queue/event consistency, and idempotency.
- The inspected tests appeared mostly to be initial scaffolding; expand tests for business rules, authorization, queues, encryption, and workflows.
- AI potential: document extraction and validation, assisted classification, inconsistency detection, and RAG over policies. Do not delegate credit decisions to an LLM without an appropriate validation and governance framework.

## Preliminary conclusion
- A three-month block of general programming fundamentals is not justified.
- Software architecture deserves high priority.
- LLM experience appears early-stage based on the visible evidence in `homemade-copilot`.
- There is not yet sufficient evidence of systematic AI evaluation.
- A practical technical assessment is needed to calibrate competencies; repositories alone are insufficient.

## Classification
- Learning projects: all four current repositories.
- Engineering projects: future projects with acceptance criteria, tests, and evaluation.
- Portfolio projects: select only when documentation, demo, and quality evidence are available.
