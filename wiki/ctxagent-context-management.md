---
type: Concept
title: CTXAgent context management
description: CTXAgent combines model-written handoffs and selective tool-result curation with a safety net and cache-aware guidance.
tags: [ai-agents, context-management]
status: draft
created: 2026-12-06
generated: { by: llm-wiki-agent/1, at: '2026-12-06T06:15:20Z' }
sources:
  - id: ctxagent-paper
    resource: ../raw/arXiv-2610.34425v1/main.tex
    scope: ../raw/arXiv-2610.34425v1/
    kind: paper
    revision: arXiv-2610.34425v1
    title: 'CTXAgent: Self-Controlled Context Management of LLM Agents'
---

**Reported:** CTXAgent is a local agent that offers a model two context-management actions: a bulk handoff that replaces earlier history with a model-written summary, and selective curation that replaces individual tool results with short notes. This is a specific implementation of [model-driven context management](model-driven-context-management.md), not a guarantee that every model uses it effectively.[^ctxagent-paper]

## Mechanism

- `compact_context(summary, keep_from, keep_ids)` archives history between the system prompt and the chosen boundary and substitutes a summary written by the agent; an archive index allows later `recall`. No separate summarizer call is required.
- `curate_context(drop=[{id, note}])` lets the agent replace selected already-used tool outputs with one-line notes while leaving unselected results intact. A review hint appears after 25 tool batches or 20k new tokens; the engine does not execute the suggested review itself.
- Guidance recommends handoffs at completed task boundaries, curation for smaller in-task clutter, and preserving user facts and standing instructions. It warns that rewrites invalidate the prompt cache from the cut. An automatic safety net masks old results by age; the deep compaction tier at 90% of the 1M window was not reached in the reported comparison.[^ctxagent-paper]

**Synthesis:** The system trades retained detail, cache reuse, and summary generation against a smaller active context; the hint and safety net mean the policy is not entirely unscaffolded. The paper's [benchmark](ctxagent-evaluation.md) measures these trade-offs under specific harness and model settings.[^ctxagent-paper]

## Source and coverage

Busch and coauthors' English-language arXiv v1 paper is the evidence; publication date and license are not specified in the local text. The package entry point, manifest, four included tables and bibliography metadata were inspected statically. The 13 PDF figures were inventoried but not visually inspected: claims here rely on prose and tables rather than reading values from graphics, so figure-only details remain unassessed. The referenced `refs` bibliography source is absent; `main.bbl` is present. External code, datasets and result rows were not inspected, and no paper code or experiments were run. This coverage limit makes the page draft.[^ctxagent-paper]

[^ctxagent-paper]: `main.tex`, Methods §CTXAgent and Baselines, Appendix “The context-management guidance” and Data and code availability; `00README.json` and package inventory.
