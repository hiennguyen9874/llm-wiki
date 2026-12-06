---
type: Concept
title: Context language model evaluation
description: Reported CLM benchmark, skill-evolution, and reinforcement-learning results depend on model, budget, and experimental protocol.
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

**Reported:** The [CLM](context-language-models.md) paper compares editable context with summary-based and action-based baselines on synthetic diagnostics, coding, research and long-horizon optimization. The results are model- and setup-specific and were not independently reproduced.[^clm-paper]

## Selected outcomes

- **Deep research:** Qwen3.6-27B achieved 59.4% on BrowseComp-Plus, reported as 11.4% relative higher accuracy and 21.5% fewer prefix-reuse FLOPs than the strongest summary baseline. The appendix specifies all 830 questions, model-based grading, a 100-turn cap excluding CLM edits, and rollback up to six times.[^clm-paper]
- **Coding:** On TerminalBench 2.1 CLM matched the strongest summary baseline using about 70% of its FLOPs; on TBLite it scored 73.7% versus 67.0% using 91% of its FLOPs. The appendix specifies 89 TerminalBench tasks and 64 turns.[^clm-paper]
- **Long horizon:** For Qwen3.6-27B on ten EdgeBench tasks, the 12-hour, best-of-three score was 44.6 at 179 prefix-reuse PFLOPs per trial versus summarization's 42.3 at 437. On six-repository Software World, six GPT-5.6-Sol agents produced 65% greater downstream speedup at the same API spend; the result is not a 65-percentage-point absolute speedup.[^clm-paper]
- **Learning:** On held-out [ContextBench](contextbench.md) KV Store, assisted skill evolution improved accuracy from 38.3% to 74.2%. After reinforcement learning on OpenResearcher, Qwen3.5-9B CLM improved on BrowseComp-Plus from 28.8% to 42.5%, at 1.34 PFLOPs/question versus 2.19 for the trained summary harness. The checkpoint was selected on held-out OpenResearcher validation questions.[^clm-paper]

Prefix-reuse FLOPs are a theoretical inference estimate that accounts for the nonmatching suffix and decoding, not a measurement of end-to-end latency, price, or total training compute. The formula omits several operations. Editing can invalidate cached work; serving with suffix reuse is a separate experiment.[^clm-paper]

## Protocol tensions and limits

**Observed:** The main Qwen3.6 figure caption says a 32K context limit and 100-turn cap, whereas the appendix specifies a 23,560-token BrowseComp-Plus budget and a 64-turn TerminalBench cap. The introduction describes the summary harness as trained with the same recipe, but the training configuration says the CLM receives an efficiency advantage and tool/format penalties while the summary harness uses task reward alone. These differences limit straightforward comparison; the source does not reconcile them.[^clm-paper]

**Reported limitations:** Mathematical optimization uses one run per method; EdgeBench uses only ten of 48 runnable public tasks and best-of-three scoring. The main summary is not an estimate of population-wide generalization. Model judging and model-specific budget handling also affect interpretation.[^clm-paper]

## Relationships

- **Evaluates:** [Context language models](context-language-models.md).
- **Complements:** [Context management benchmark findings](context-management-benchmark-findings.md), a separate study with different models and protocols.

## Coverage

The paper and appendix, including embedded tables and linked LaTeX table inputs, were inspected as text. Numerical claims above come from prose or tables; plot PDFs and image assets were inventoried but not visually inspected, so plot-only detail and uncertainty remain pending. No code, external repository, benchmark, or experiment was executed or independently checked; package identity and general coverage are documented in [Context language models](context-language-models.md).[^clm-paper]

[^clm-paper]: `paper.tex`, “Evaluating CLMs Zero-Shot on Long-Horizon Agentic Tasks,” `fig:pareto_27b` caption, “Learning Better Context-Management Strategies,” `tab:rl_main`, introduction; `appendix_clean.tex`, “Prefix-Reuse FLOPs Computation,” “Experimental Configurations,” “Supplementary Results” and “In-context evolution”; `tables/open_problems_main_compact.tex`.
