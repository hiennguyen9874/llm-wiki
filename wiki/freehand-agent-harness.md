---
type: Concept
title: Freehand agent harness
description: Freehand delegates task strategy, command timing, and editable context to the model while retaining environmental safety boundaries.
tags: [ai-agents, agent-harness, context-management]
status: draft
created: 2026-12-06
generated: { by: llm-wiki-agent/1, at: '2026-12-06T06:18:47Z' }
sources:
  - id: freehand-paper
    resource: ../raw/arXiv-2612.02442v1/main.tex
    scope: ../raw/arXiv-2612.02442v1/
    kind: paper
    revision: arXiv-2612.02442v1
    title: 'Freehand: The Bitter Lesson Comes to Agent Harnesses'
---

**Reported:** Freehand is a general-purpose single-agent harness that gives the model a shell, editable conversation memory, and resource feedback rather than prescribing task strategy, specialized tools, or threshold-driven compaction. The authors hypothesize that such presets help weaker models but can constrain frontier models; this is a setting-dependent hypothesis, not a universal safety or performance guarantee.[^freehand-paper]

## Runtime and memory

- A roughly 200-word system prompt describes the runtime; `bash(command, timeout_s?)` runs in the task directory, with a 120-second default and a model-selectable range of 1–86,400 seconds. A response without a tool call ends the loop.
- The provider-native message array is written to `transcript.json`; after a shell call, edits are adopted for the subsequent request, with malformed or API-rejected edits reverted and reported. The model can prune, summarize, reorganize, or insert native image blocks for later viewing.
- A per-turn footer reports context size, turn count, cumulative tokens, cost, and elapsed time. Unchanged prefixes can retain prompt-cache hits; edits may require partial cache rebuilding. Host permissions, sandboxing, and total budgets remain external boundaries. Shell access and editable history are not themselves security controls.[^freehand-paper]

**Synthesis:** Unlike the archive-backed event API in [model-driven context management](model-driven-context-management.md), Freehand exposes the active transcript directly; the paper does not establish an equivalent recoverable event archive. [CTXAgent](ctxagent-context-management.md) instead supplies structured handoff and curation tools and a safety net. These designs differ in interfaces and safeguards, so their benchmark outcomes cannot be attributed to one isolated feature.[^freehand-paper]

## Relationships

- **Evaluated by:** [Freehand harness evaluation](freehand-harness-evaluation.md) details the authors' comparisons, ablations, and limits.
- **Implements:** [Model-driven context management](model-driven-context-management.md) via direct transcript editing rather than a dedicated compaction API.

## Source and coverage

The English paper by Zezi Zeng and coauthors is dated December 2026 and identifies a [code repository](https://github.com/microsoft/FreeHand); the external repository was not inspected. The captured project page was subsequently inspected; see [Freehand harness evaluation](freehand-harness-evaluation.md) for its coverage. The local `main.tex`, manifest, bibliography, and seven substantive figure PDFs (rendered as a contact sheet) were inspected; the two style files and Microsoft logo are presentation dependencies, excluded from substantive analysis. The PDF plots were inspected at overview scale; fine visual details may remain unassessed. No paper code or experiments were executed; raw trial records, software license, and exact publication day were not established. The paper's claims are author-reported, not independent verification. These evidence limits make this page draft.[^freehand-paper]

[^freehand-paper]: `main.tex`, title and abstract, §§Introduction, Freehand, Impact Statement, Appendix “Freehand Specification and Context-Editing Protocol”; `00README.json`, `references.bib`, and `figures/fig2_method.pdf`.
