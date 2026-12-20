# Model tiers

## Current product: no runtime LLM tier

Finora's documented application uses a deterministic React/Express/PostgreSQL workflow. The inspected package.json lists no dedicated LLM SDK, and the README does not describe model inference. The deployed demo displays financial summaries and a generic insight, not verified AI-generated advice. A full source audit was not performed.

| Tier | Status | Model | Purpose |
|---|---|---|---|
| Core tracker | Existing documented product | None identified | CRUD, budget and savings summaries, charts |
| AI assistant | Not implemented/verified | None selected | Potential future explanatory support only |

There is no measured token usage, model latency, evaluation result or inference cost. Do not claim model integration where there is no evidence.

If AI is a mandatory submission requirement, the existing project may not qualify. Do not add a model name to satisfy the form. If implemented later, document the exact provider/model identifier, fallback, consent and redaction, limits, evaluation, dated pricing and failure behavior. Do not allow a model to initiate transfers or give personalized regulated financial advice.
