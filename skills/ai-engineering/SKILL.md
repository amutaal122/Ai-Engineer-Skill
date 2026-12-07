# AI Engineering

Use this skill to design, implement, evaluate, or operate applications that use large language models, embeddings, retrieval, or AI agents.

## Workflow

1. **Define the outcome.** Identify users, inputs, expected outputs, failure impact, latency and cost constraints, and what must remain under human control.
2. **Inspect the system.** Follow existing architecture, model/provider integrations, data flows, deployment patterns, and tests. Confirm which data may leave the environment.
3. **Choose the simplest design.** Use a direct model call when sufficient. Add retrieval, tools, or agent loops only to meet a concrete requirement. Define boundaries for tool access and untrusted input.
4. **Build a representative evaluation set.** Include ordinary cases, edge cases, ambiguous requests, and likely failure modes. Keep test data safe to share and representative of permitted use.
5. **Implement and evaluate.** Validate inputs and outputs, handle timeouts and provider errors, and measure task quality alongside latency and cost. Compare changes against a baseline.
6. **Prepare for operation.** Add appropriate observability, usage limits, fallback behavior, and a rollback path without logging secrets or unnecessary user content.

## Design and review checklist

- Treat user content, retrieved documents, and model responses as untrusted data; do not let them override application policy or grant tools extra authority.
- Restrict tools to the minimum actions and data required. Require confirmation for consequential external actions.
- For retrieval, check source quality, permissions, freshness, and whether answers are grounded in retrieved evidence.
- Make structured-output requirements explicit and validate outputs before using them in application logic.
- Avoid claiming deterministic behavior where model output is probabilistic. Surface uncertainty and offer a safe fallback.
- Test refusal, malformed output, empty context, provider failure, and prompt-injection scenarios relevant to the application.
- Document model, prompt, and data assumptions that affect reproducibility or user expectations.

## Deliverable

Summarize the design, changed behavior, evaluation results, known limitations, and any operational or privacy considerations. Distinguish measured results from estimates.
