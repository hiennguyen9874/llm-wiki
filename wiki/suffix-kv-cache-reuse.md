---
type: Concept
title: Suffix KV cache reuse
description: Reusing cached computation for unchanged text after a context edit can reduce prefill work approximately.
tags: [ai-agents, inference, context-management]
status: draft
created: 2026-12-06
generated: { by: llm-wiki-agent/1, at: '2026-12-06T11:58:14Z' }
sources:
  - id: nvidia-context
    resource: ../raw/2026-11-23-model-driven-context-management/index.md
    scope: ../raw/2026-11-23-model-driven-context-management/
    kind: article
    title: 'Letting Models Manage Their Own Context: Where We Stand'
  - id: nvidia-paper
    resource: ../raw/arXiv-2611.34147v1/main.tex
    scope: ../raw/arXiv-2611.34147v1/
    kind: paper
    revision: arXiv-2611.34147v1
    title: 'Letting Models Manage Their Own Context: Where We Stand'
  - id: clm-paper
    resource: ../raw/arXiv-2609.37725v1/paper.tex
    scope: ../raw/arXiv-2609.37725v1/
    kind: paper
    revision: arXiv-2609.37725v1
    title: Context Language Models
---

**Reported:** Suffix KV cache reuse approximates inference after a context edit by reusing cached state for unchanged text after the edit, rather than recomputing the entire suffix. Standard prefix caching reuses only the portion before the first change; consequently a shorter edited prompt does not automatically imply less compute.[^nvidia-context]

## Evidence and constraints

**Observed:** The local figure depicts cached segments A, B and C before an edit; after B is replaced by a summary, ordinary prefix caching retains A but recomputes the summary and C.[^nvidia-context]

**Reported:** NVIDIA paired NOOA with a suffix-reuse prototype in SGLang using Qwen3.6-27B at a 32K budget. Across MLE-bench Lite, OfficeQA Pro and DeepSWE, it reported 4–15% less prefill compute per request than standard prefix caching and no measurable task-accuracy impact, in its prose. OfficeQA's surviving suffix averaged about 10K tokens, roughly 60% of the prompt. This is an approximation and “no measurable impact” is not proof of equivalence in other settings.[^nvidia-context]

## Paper figure qualifications

**Observed:** The paper's figure reports prefilled-token reductions (model-driven / harness-driven) of 15.1% ± 0.8 / 12.6% ± 0.7 for OfficeQA, 5.6% ± 1.1 / 5.3% ± 1.2 for MLE-bench Lite, and 4.3% ± 0.3 / 1.0% ± 0.2 for DeepSWE. Thus the 4–15% prose range does not cover the plotted 1.0% harness-driven result. The reward panel shows MLE harness-driven +0.081 ± 0.05, while the paper says no measurable impact; the meaning of the error bars and significance test is not specified in the caption, so the apparent tension cannot be resolved from the figure alone.[^nvidia-paper]

## Context language model implementation

**Reported:** A separate CLM paper patches SGLang to diff successive prompts, relocate up to six longest surviving spans into session-private cache slots, and re-rotate full-attention keys; allocation failure falls back to normal prefill. For hybrid linear-attention layers it instead resumes from a recurrent-state snapshot, so inserted content is not recomputed in those layers. Reused state is stale relative to the edited prefix, hence approximate. On BrowseComp-Plus the authors report matched performance at 65% of standard SGLang's empirical compute; of 7.8% of prompt tokens additionally reused, 5.3 percentage points came from stripped reasoning tokens and 2.5 from other edits. A 64-question span-cap sweep is limited evidence, not a general guarantee.[^clm-paper]

## Relationships

- **Supports:** [Model-driven context management](model-driven-context-management.md) by reducing recomputation after history edits; the prototype was also tested with harness-driven compaction.
- **Supports:** [Context language models](context-language-models.md), whose file edits can invalidate prefix cache.
- **Complements:** [Context management benchmark findings](context-management-benchmark-findings.md) distinguishes cumulative input tokens from actual prefill work.

## Evidence limits

The result is reported, not reproduced. The article's figure 10 is absent from its capture, but the related paper's plot PDFs were inspected; the prototype implementation, raw runs, and error-bar definition remain unavailable. The paper measures prefill work rather than end-to-end latency or cost and tests only one model and engine. The page remains draft; external papers were not inspected.[^nvidia-context][^nvidia-paper]

The CLM paper and appendix were inspected as text, but its plot PDFs and implementation were not inspected or run; its numerical claims remain author-reported.[^clm-paper]

[^clm-paper]: `paper.tex`, “Efficient Serving with Suffix Cache Reuse”; `appendix_clean.tex`, “Suffix Cache Reuse,” implementation, span-cap sensitivity and stripped-reasoning discussion.
[^nvidia-context]: Local article, “From fewer tokens to cheaper inference,” figures 9–10 and assets/figure-9.svg.
[^nvidia-paper]: `main.tex`, “From Fewer Tokens to Cheaper Inference,” `fig:suffix` caption and “Limitations”; `figures/suffix_prefill.pdf` and `figures/suffix_reward.pdf`.
