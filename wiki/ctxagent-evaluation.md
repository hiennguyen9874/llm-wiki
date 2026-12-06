---
type: Concept
title: CTXAgent evaluation and cache economics
description: CTXAgent's reported model and harness comparisons show that self-compaction savings depend on model behavior and cache pricing.
tags: [ai-agents, evaluation, context-management]
status: draft
created: 2026-12-06
generated: { by: llm-wiki-agent/1, at: '2026-12-06T06:23:01Z' }
sources:
  - id: ctxagent-paper
    resource: ../raw/arXiv-2610.34425v1/main.tex
    scope: ../raw/arXiv-2610.34425v1/
    kind: paper
    revision: arXiv-2610.34425v1
    title: 'CTXAgent: Self-Controlled Context Management of LLM Agents'
  - id: wang-context
    resource: ../raw/models-can-manage-their-own-context/index.md
    scope: ../raw/models-can-manage-their-own-context/
    kind: article
    title: 'Models can manage their own context now. They still need to be told when.'
---

**Reported:** In the CTXAgent paper, [model-controlled compaction and curation](ctxagent-context-management.md) reduced cost for some models, but results depended on the model, workload, harness and prompt-cache prices. The authors report that Opus 5.5 with CTXAgent cost 34% less than Claude Code at an explicit 200k window and 49% less than its default on mixed sessions, with similar task success; the experiment is small and not independently reproduced.[^ctxagent-paper]

## Design

Seven models ran three mixed sessions each with CTXAgent tools enabled (A) and disabled (B); five models also ran three hard sessions. Mixed sessions had 101–115 turns, coding exercises, dependent SciCode steps, planted facts, ephemeral observations and standing rules; hard sessions had 35–36 turns combining SWE-bench Pro, Terminal-Bench 4.0 and SciCode-Verified. A separate harness comparison used Opus 5.5 or Sol 6.1, shared session scripts and a common proxy; only the matching vendor CLI was used with each vendor's model. A 212-turn marathon had one session per arm. Compaction was inferred from consecutive request drops exceeding both 25% and 10k tokens. Prices included cached reads, writes, fresh input and output at a single provider's list rates.[^ctxagent-paper]

## Results and interpretation

- **Reported:** On mixed sessions Opus A versus B cost $4.80 versus $8.37 per session and passed 77 versus 80 of 80 solvable SciCode steps; Sol cost $5.03 versus $7.30 and passed 71 versus 72. On hard sessions, Opus passed 39 versus 35 of 51 tasks at $10.72 versus $12.71; Sol passed 37 versus 34 at $4.81 versus $11.57. These are different workloads, not interchangeable estimates.[^ctxagent-paper]
- **Reported:** Sol's CTXAgent cost 16% more than Codex at 200k on mixed sessions, despite a smaller context, with 20% more requests and 2.4 times the output tokens; on the single marathon it cost $26.29 versus $12.14. Thus enabling tools versus no management and comparing whole harnesses answer different questions.[^ctxagent-paper]
- **Reported:** Fable's mixed-session cost was $19.46 versus $19.14 despite a smaller context; the authors attribute much of the difference between models to cache-read pricing. Muse Wonder's self-managed arm cost about 20% more; provider-side misses occurred even without rewrites. Summarization output and cache invalidation can offset savings from shorter prompts.[^ctxagent-paper]
- **Reported:** The memory probes were at or near ceiling, limiting their ability to rank harnesses. Four SciCode dev steps were excluded from the 46-step solvable subset because targets were inadequately specified; all arms still attempted them. The appendix says all reference solutions pass the checker but also quotes an external audit saying the reference fails one test for step 70.8; the apparent discrepancy is unresolved here.[^ctxagent-paper]

## Separate token-cost example

**Reported:** In a separate 24-run Codex experiment, Jake Wang says a 28% reduction in coding-agent input tokens reduced estimated cost by about 4%: 122,496 of 129,831 removed tokens were cache-served at one twentieth of the normal price. This is an illustration of cache pricing, not a measurement of NVIDIA's compaction experiment; the linked underlying experiment was not inspected here. Wang recommends counting cached input, uncached input and output separately alongside task success.[^wang-context]

## Limits and relationships

Only three seeds per principal condition and one marathon per arm limit generalization. The comparison changes more than the compaction policy: tools and prompt sections are removed in arm B, and production harnesses differ in implementation and window. The paper reports exact paired McNemar tests, but a nonsignificant difference does not establish equivalence. Costs are time- and provider-specific; external run rows and code were not inspected. Unlike NVIDIA's [benchmark findings](context-management-benchmark-findings.md), this paper studies long interleaved coding sessions and dollar cost rather than the same tasks and measurement protocol; differences should not be treated as a direct contradiction.[^ctxagent-paper]

The local entry point, manifest, four included tables and bibliography metadata were inspected; all 13 figures were inventoried but not visually reviewed, and figure-only details are excluded. The source bibliography `refs` is absent, though `main.bbl` is present. No experiments were run; these coverage limits leave the page draft.[^ctxagent-paper]

The Wang article's local capture was inspected; its upstream article and linked cost experiment and calculator were not retrieved, and its capture date and license are unspecified. Its numerical example is author-reported, not independently reproduced.[^wang-context]

[^wang-context]: Local article, “41% fewer tokens is not a 41% smaller bill,” “What I would build from this,” and “Sources.”
[^ctxagent-paper]: `main.tex`, Methods §§Benchmark base datasets, Benchmark assembly, Baselines and Metrics and statistics; Results §§Model comparison and Harness comparison; Discussion §Limitations; Appendix “Unsolvable-as-specified SciCode steps” and Tables; `tables/p5_models.tex`, `tables/p8_hard.tex`, `tables/p8_tasks.tex`, `tables/mixdep_sessions.tex`.
