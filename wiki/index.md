---
okf_version: "0.2"
---

# LLM Wiki

The complete retrieval map for compiled knowledge. See [LLM Wiki Contract](../AGENTS.md) for storage and maintenance rules.

## Concepts

- [Context language model evaluation](context-language-model-evaluation.md) — Reported CLM benchmark, skill-evolution, and reinforcement-learning results depend on model, budget, and experimental protocol.
- [Context language models](context-language-models.md) — Context language models expose the live context as an editable file and can learn context-management strategies through instructions or reinforcement learning.
- [Context management benchmark findings](context-management-benchmark-findings.md) — NVIDIA's comparison of model-driven and harness-driven compaction shows model- and budget-dependent performance.
- [ContextBench](contextbench.md) — ContextBench diagnoses retention, in-place updates, and offloading under controlled context pressure.
- [CTXAgent context management](ctxagent-context-management.md) — CTXAgent combines model-written handoffs and selective tool-result curation with a safety net and cache-aware guidance.
- [CTXAgent evaluation and cache economics](ctxagent-evaluation.md) — CTXAgent's reported model and harness comparisons show that self-compaction savings depend on model behavior and cache pricing.
- [Freehand agent harness](freehand-agent-harness.md) — Freehand delegates task strategy, command timing, and editable context to the model while retaining environmental safety boundaries.
- [Freehand harness evaluation](freehand-harness-evaluation.md) — Freehand's reported harness comparisons and ablations show model-dependent gains, with important statistical and runtime limits.
- [Model-driven context management](model-driven-context-management.md) — Agent models decide when and how to compact their own history, with archived events available for retrieval.
- [Suffix KV cache reuse](suffix-kv-cache-reuse.md) — Reusing cached computation for unchanged text after a context edit can reduce prefill work approximately.
