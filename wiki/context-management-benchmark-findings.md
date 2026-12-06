---
type: Concept
title: Context management benchmark findings
description: NVIDIA's comparison of model-driven and harness-driven compaction shows model- and budget-dependent performance.
tags: [ai-agents, evaluation, context-management]
status: draft
created: 2026-12-06
generated: { by: llm-wiki-agent/1, at: '2026-12-06T06:22:22Z' }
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
  - id: dair-paper-capture
    resource: ../raw/letting-models-manage-their-own-context-where-we-stand-2611-34147/index.md
    scope: ../raw/letting-models-manage-their-own-context-where-we-stand-2611-34147/
    kind: article
    title: 'Letting Models Manage Their Own Context: Where We Stand'
---

**Reported:** NVIDIA found that [model-driven context management](model-driven-context-management.md) can outperform threshold-triggered harness compaction, especially under tight context budgets, but gains vary by model and workload. On OfficeQA Pro v2, GPT-6.1 Sol reportedly improved from 21% to 56% at 32K; results are not a general guarantee for other harnesses or tasks.[^nvidia-context]

## Design

OfficeQA Pro v2 has 90 questions over a pre-parsed corpus of U.S. federal receipts and expenditures; MLE-bench Lite has 22 Kaggle competitions. Budgets ranged from 8K to 512K. The baseline summarized earlier history at 80% usage, retaining initial instructions and the 10 latest events. The model-driven arm had the NOOA API, live usage, a prompt to consider compaction only at 85%, and a near-limit warning. Requests beyond the hard budget triggered removal of oldest events and retry; three failures counted as a wrong answer. Thus the comparison changes both the policy and its prompting, not merely who invokes an identical procedure.[^nvidia-context]

OfficeQA score is passed tasks across 90 trials including errors, with points representing equal-weight replicate means and bars spanning replicate min–max. MLE scores include leaderboard percentile with missing scores as zero and medal counts; points average verified runs. The article reports smaller effects on MLE-bench Lite, mostly at the tightest budgets, and convergence at larger budgets for OfficeQA.[^nvidia-context]

## Findings and qualifications

- **Reported:** GPT, Kimi and DeepSeek used the API in 42–53% of tasks across budgets, while Opus did so in 4%. Median request shrink factors per compaction were 3.7×, 2.1×, 1.8× and 1.5× respectively. Reopening archived events occurred after 19%, 7%, 3% and 14% of calls; the article describes these as lower bounds and the Opus estimate as noisy.[^nvidia-context]
- **Reported:** At 32K, Kimi used 36M cumulative input tokens versus 62M for the baseline and scored 43% versus 41%. At 64K it used about 11% fewer cumulative input tokens while scoring 57% versus 52%. These counts include cached tokens on every turn, not actual prefill compute or monetary cost.[^nvidia-context]
- **Reported:** Without the 85% timing instruction, early compaction increased for some models and Kimi and DeepSeek scored about eight points below baseline at budgets of 128K and above. Different prompting can therefore change the comparison.[^nvidia-context]

- **Reported:** At 64K, after the first pressure warning GPT read API documentation before compaction in 69% of episodes, DeepSeek inspected history first in 46%, and Kimi compacted immediately in 49%; Opus usually returned an answer instead. These episode categories are not causal explanations.[^nvidia-paper]

## Related evaluation

[CTXAgent evaluation and cache economics](ctxagent-evaluation.md) examines a different two-tool policy on interleaved coding sessions, including monetary costs; its results are not directly comparable to these benchmarks.

## Evidence limits

Results are authors' reports, not independently reproduced. The article capture omits plots, but the related paper package contains them. The paper's OfficeQA plots use replicate min–max bars, not confidence intervals; run data, replicate counts, hardware and full experimental details remain unavailable. Small benchmarks, simulated pressure and the oldest-event fallback limit generalization. The paper and article are related reports of the same work, not independent corroboration. External studies were not checked; this page remains draft.[^nvidia-context][^nvidia-paper]

The paper's `main.tex`, metadata, two TikZ inputs, bibliography and all 30 figure PDFs were inspected statically (plots rendered as contact sheets); the class file and logo are presentation assets, and external references were not retrieved. No paper code, experiments or document build was run. License and exact release date were not established from that package; no underlying traces or prototype code were included.[^nvidia-paper]

**Observed:** The DAIR.AI Academy capture's first-page image labels the report `arXiv:2611.34147v1` and bears the date 25 November 2026 and an NVIDIA all-rights-reserved notice. Its curator summary and abstract repeat findings already covered here, not independent corroboration. The local capture and first-page image were inspected; the upstream page was not checked, and the capture's own publication date, capture date and license are unspecified.[^dair-paper-capture]

[^nvidia-context]: Local article, “Experimental setup,” “The promise of model-driven context management” and figure 2 captions, “Some models get it more than others” and figures 3–5, “Context anxiety” and figures 6–7, “From fewer tokens to cheaper inference” and figure 8.
[^nvidia-paper]: `main.tex`, “Experimental Setup,” “Some Models Get It More Than Others,” “Limitations” and figure `fig:pressure`; `figures/pressure_gpt.pdf`, `pressure_kimi.pdf`, `pressure_deepseek.pdf`, `pressure_opus.pdf`.
[^dair-paper-capture]: Local `index.md`, “The curator’s take,” “Key points” and “Abstract”; `assets/image.png`, first-page arXiv margin and copyright footer.
