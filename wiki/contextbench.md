---
type: Concept
title: ContextBench
description: ContextBench diagnoses retention, in-place updates, and offloading under controlled context pressure.
tags: [ai-agents, context-management, evaluation]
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

**Reported:** ContextBench is a synthetic diagnostic suite designed to isolate how agents retain, update, offload and retrieve information as inputs exceed their context budget. Its four tasks are Needle Retention (retain exact lines), Sudoku Sketchpad (update a 16×16 board), KV Store (retrieve exact values) and Log Triage (answer log lookup and count queries).[^clm-paper]

## Protocol and interpretation

**Reported:** The environment streams operations as user messages; the agent signals when ready for the next operation. Pressure is total streamed input divided by the 32,768-token context limit, with 2,048 tokens reserved for replies. Required retained information must fit within half the usable budget with a margin. Metrics are graded from the agent's context, not from answers held only in files. Baselines receive method-specific operating skills and a shared task instruction; the pilot uses GPT-5.4, typically four seeds per level and eight at selected levels.[^clm-paper]

**Reported:** Existing baselines exhibit failures including lossy summary retention, cumbersome board updates and inability to evict offloaded content on demand. The authors' isolation claim is a design intention: instruction following and tool-use behavior remain part of this specific test, and synthetic results alone do not establish real-world effectiveness.[^clm-paper]

## Relationships

- **Evaluates:** [Context language models](context-language-models.md) and alternative context mechanisms.
- **Supports:** [Context language model evaluation](context-language-model-evaluation.md) includes held-out skill-evolution results.

## Coverage

Task definitions, baseline skills and protocol were read in the local paper and appendix. Task illustrations and result plots were not visually inspected; exact plotted comparisons and uncertainty are pending. No benchmark was run. See [source coverage](context-language-models.md#source-and-coverage).[^clm-paper]

[^clm-paper]: `paper.tex`, “Pilot Study with ContextBench”; `appendix_clean.tex`, “ContextBench,” task table and method skills, and “Experimental Configurations: ContextBench.”
