# 12-Month Roadmap

Months are sequencing guidance. Extend a stage if its exit criteria have not been demonstrated.

## Stage 0 — Alignment and architecture (weeks 1–2)
**Goal:** diagnose architecture skills and agree on methods, stack, and standards.
- Review modular architecture, boundaries, coupling, and dependencies.
- Revisit consistency, resilience, events, queues, idempotency, and observability.
- Learn to evaluate decisions through trade-offs, not memorize patterns.
**Deliverable:** one ADR and a small technical design with diagrams and failure scenarios.
**Exit criteria:** explain a system's boundaries, flows, failure modes, and design choices.

## Stage 1 — Applied AI Engineering (months 1–3)
**Topics:** LLM APIs, structured prompting and outputs, embeddings, chunking, retrieval, reranking, RAG, evals, security, latency, cost, and observability.
**Courses:** Boot.dev Learn AI Coding as a parallel practice track; Ed Donner AI Engineer Core Track; Boot.dev Learn Retrieval Augmented Generation for deeper practice.
**Project:** RAG over a bounded, realistic corpus.
**Exit criteria:**
- Reproducible evaluation dataset.
- Retrieval and answer-quality metrics.
- Comparison of at least two retrieval strategies.
- Failure and prompt-injection tests.
- Latency and cost tracking.
- Documented limitations.

## Stage 2 — Agentic Systems Engineering (months 4–6)
**Topics:** tool/function calling, agent loops, workflows, state, memory, MCP, permissions, sandboxing, human-in-the-loop, autonomy boundaries, traceability, and evaluation.
**Courses:** Boot.dev Build an AI Agent in Python; Ed Donner Agentic Track; official MCP documentation as needed.
**Project:** an agent that solves bounded tasks using least-privilege tools.
**Exit criteria:**
- Validated tool schemas.
- Authorization for each tool and action.
- Human approval for sensitive operations.
- Step, time, and budget limits.
- Reproducible traces.
- Evals for success, errors, and unsafe behavior.

## Stage 3 — Production and integration / FDE (months 7–9)
**Topics:** discovery, enterprise API integration, identity and permissions, deployment, CI/CD, observability, resilience, cost, secrets management, and handover.
**Project:** integrate an AI capability into an authorized real or simulated business workflow.
**Exit criteria:** end-to-end demo, architecture documentation, runbook, metrics, threat model, and handover plan.

## Stage 4 — Consolidation and future direction (months 10–12)
**Topics:** advanced architecture, optimization, comparative evaluation, portfolio quality, interviews, and role analysis.
**Project:** an integrative project or hardening of earlier work.
**Exit criteria:** 2–3 presentable repositories, demos, ADRs, reproducible results, and a clear narrative of decisions and trade-offs.

## Stage reviews
Do not advance based on calendar alone. Ask:
- Can the concept be explained without repeating definitions?
- Can it be implemented with documentation?
- Can failures be diagnosed?
- Can quality be measured and trade-offs justified?
- Can the system be maintained and explained to another engineer?
