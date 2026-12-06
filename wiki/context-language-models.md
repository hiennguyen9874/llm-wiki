---
type: Concept
title: Context language models
description: Context language models expose the live context as an editable file and can learn context-management strategies through instructions or reinforcement learning.
tags: [ai-agents, context-management]
status: draft
created: 2026-12-06
generated: { by: llm-wiki-agent/1, at: '2026-12-06T11:58:14Z' }
sources:
  - id: clm-paper
    resource: ../raw/arXiv-2609.37725v1/paper.tex
    scope: ../raw/arXiv-2609.37725v1/
    kind: paper
    revision: arXiv-2609.37725v1
    title: Context Language Models
---

**Reported:** A context language model (CLM) controls its next live context rather than only appending to the current one. The paper implements this by mirroring the context to a file whose path is in the system prompt; Bash edits are synchronized into the next model call, and normal generation appends by default. Separate files can represent agent or subagent contexts.[^clm-paper]

## Mechanism and learning

**Reported:** Unrestricted file operations allow the model to define its own transformations, rather than choosing only among predefined compaction actions. Illustrative trajectories include maintaining orchestration ledgers, summarizing search results, and defining reusable compaction functions. An editable live context differs from external memory: stored information becomes model-visible only when retrieved.[^clm-paper]

**Reported:** One-sentence instructions can steer edit timing, subtask boundaries, and backups. A skill-evolution loop proposes skills from training trajectories, selects candidates on development data, and evaluates the frozen selection on held-out data. The paper also applies stepwise GRPO: outcome advantage is assigned to each trajectory segment; a clipped efficiency advantage compares prefix-reuse FLOPs only among successful rollouts, and is zero when fewer than two succeed. This avoids rewarding failed trajectories merely for being cheap.[^clm-paper]

**Reported safety limit:** Editable context can preserve injected or self-generated instructions; the authors identify this as an attack surface, not a solved security boundary. The paper also finds imperfect context-length awareness and uses budget reminders in its main configurations.[^clm-paper]

## Relationships

- **Extends:** [Model-driven context management](model-driven-context-management.md) from predefined actions to direct live-context editing.
- **Evaluated by:** [Context language model evaluation](context-language-model-evaluation.md) and [ContextBench](contextbench.md).
- **Uses:** [Suffix KV cache reuse](suffix-kv-cache-reuse.md) as an optional, approximate serving optimization.

## Source and coverage

The English-language paper by Rulin Shao and coauthors identifies a [code repository](https://github.com/facebookresearch/context-language-models); the external repository and license were not inspected. Its source uses a dynamic date, so publication date is not established locally. **Observed:** `paper.tex`, `appendix_clean.tex`, `figures/clm_examples.tex`, both table inputs, and `00README.json` were read; the latter identifies `paper.tex` as the entry point. The LaTeX macro and class files, fonts, bibliography/style and logo are supporting typesetting or references, not independently checked evidence. Figure assets were inventoried but not visually inspected; this limits plot-only claims and leaves this synthesis draft. No paper code or experiment was executed. The local package is a version-labeled snapshot, not independent verification.[^clm-paper]

[^clm-paper]: `paper.tex`, title and authors, “Context Language Models,” “In-Context Learning and Reinforcement Learning,” “Discussion and Future Work”; `figures/clm_examples.tex`; `appendix_clean.tex`, “Extended Related Work,” “Experimental Configurations,” “Analysis on the Context Length Awareness of Existing LMs”; `00README.json`.
