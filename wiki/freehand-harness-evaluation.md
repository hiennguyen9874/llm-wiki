---
type: Concept
title: Freehand harness evaluation
description: Freehand's reported harness comparisons and ablations show model-dependent gains, with important statistical and runtime limits.
tags: [ai-agents, agent-harness, evaluation, context-management]
status: draft
created: 2026-12-06
generated: { by: llm-wiki-agent/1, at: '2026-12-06T06:20:21Z' }
sources:
  - id: freehand-paper
    resource: ../raw/arXiv-2612.02442v1/main.tex
    scope: ../raw/arXiv-2612.02442v1/
    kind: paper
    revision: arXiv-2612.02442v1
    title: 'Freehand: The Bitter Lesson Comes to Agent Harnesses'
  - id: freehand-project-page
    resource: ../raw/freehand/index.md
    scope: ../raw/freehand/
    kind: article
    title: 'Freehand: The Bitter Lesson Comes to Agent Harnesses — project page'
---

**Reported:** The authors compare [Freehand](freehand-agent-harness.md) with first- and third-party harnesses across five benchmarks and three frontier model families. Their 11 model–benchmark settings show higher mean scores and lower mean costs than first-party harnesses, but the results do not establish superiority for every task, model, or deployment.[^freehand-paper]

## Evaluation and findings

- The suites comprise Terminal-Bench 4 (63 tasks, five rounds), Terminal-Bench Science (70, three), Agents' Last Exam (105, three), OSWorld 2.1 (108, three), and AutomationBench (600, two). GPT-6-astra and Claude Opus 5.5 were evaluated on all five; Gemini 4 Carbon only on Terminal-Bench 4. All used high reasoning effort, official verifiers, matched task environments, and pinned harness versions. On OSWorld the baselines also received GUI MCP tools; Freehand used bash alone.[^freehand-paper]
- **Reported:** Across 11 first-party comparisons, macro score advantage was 5.1 percentage points (95% CI 3.3–7.0); the reduction in aggregate mean per-task cost was 49.2% (95% CI 41.5–54.9), versus a 46.4% equal-weight mean of per-setting percentage reductions. Aggregate score and cost tests report p < 0.001; only 4 of 11 individual first-party score comparisons survive Holm correction. Some baseline usage records were incomplete, so reported baseline costs are lower bounds.[^freehand-paper]
- **Reported:** On Terminal-Bench 4, lower-tier GPT-6 Sol, Claude Sonnet 5.5, and DeepSeek V4.1 Flash scored 5.1–6.7 points higher with their first-party harnesses. The Claude within-family frontier-versus-lower interaction was +13.7 points (95% CI 4.1–23.5); the GPT interaction was borderline (permutation p approximately 0.05). These are limited model pairings, not a general model-capability threshold.[^freehand-paper]

## Ablations and interpretation

**Reported:** On GPT-6-astra, replacing transcript editing with 90% automatic summarization raised mean cost from $1.92 to $2.28 on ALE and $3.12 to $3.35 on Terminal-Bench 4. ALE met the authors' ±3-point equivalence margin for score; Terminal-Bench 4 did not establish equivalence, and its cost increase was borderline (p = 0.058). This arm also removes the status footer and adds an image helper, so it does not isolate transcript editing alone.[^freehand-paper]

Restoring Codex's prompt and tools together increased costs and reduced mean scores; the ALE score difference was not significant after correction for the four ablation score tests, and the Terminal-Bench difference was underpowered. Because prompt and tools change together, their individual causal effects cannot be separated. The mini-swe-agent comparison also changes several features at once. **Synthesis:** These findings support testing harness design by model and workload, rather than treating either minimalism or preset guidance as universally optimal.[^freehand-paper]

## Illustrative trajectories

**Reported:** The project page describes three individual runs, not representative performance estimates: GUI scripting and screenshot pruning booked rail tickets for $9.95 versus a failed Codex run at $57.45; converting PDFs to text and grepping cost $2.66 versus OpenCode's $13.09 at similar scores; and a model-selected long timeout avoided repeated polling, costing $2.28 versus $70.77 for mini-swe-agent. These comparisons change multiple harness affordances at once.[^freehand-project-page]

In a separate prompt-swap experiment on a reported benign docking-pose task, the page reports 10/10 first-turn refusals with the Codex prompt versus 10/10 passes with Freehand's prompt. This is a narrow task-specific result, not a general safety assessment.[^freehand-project-page]

## Timing and evidence limits

**Reported:** Main-table times are normalized for host, concurrency and API drift; the first-party aggregate runtime difference was not significant (p = 0.380). A matched lockstep rerun reported the lowest macro-average time for Freehand, but included only 44 non-long-tail tasks completed normally by all five harnesses and both models; it is not a full-suite runtime estimate. Freehand was not fastest in every setting.[^freehand-paper]

Results and tests are author-reported, not reproduced. The source package lacks underlying per-task data and execution code; external repositories, benchmarks, and verifiers were not inspected. The local LaTeX paper, manifest, bibliography, and seven substantive figures were inspected; figures were rendered at overview scale. Presentation styles and logo were excluded, and no experiments were run. See [Freehand agent harness](freehand-agent-harness.md) for source identity and coverage. The separate [context management benchmark findings](context-management-benchmark-findings.md) use different models, prompts, budgets and APIs and are not directly comparable.[^freehand-paper]

The captured [project page](../raw/freehand/index.md) was inspected as a secondary author presentation of the paper, not independent corroboration. Its five PNG attachments were not visually inspected: their relevant comparisons are reproduced in the image alt text and surrounding prose. The inline SVG is illustrative; the captured results table has headers but no rows. Publication and capture dates, license, and underlying trajectories were not established for the page; no experiments were executed.[^freehand-project-page]

[^freehand-project-page]: `index.md`, §§Abstract, What Freehand keeps, Four cases, up close (including image alt text), All results, Cite.

[^freehand-paper]: `main.tex`, §§Experimental Setup, Main Results, Controlled Ablations and Scale Comparison; Appendices “Experimental Setup, Pinned Versions, and Accounting,” “Controlled Ablations and Lower-Tier Scale Comparison,” “Statistical Significance Analysis” (Tables `sig_agg`, `sig_ablation`, `sig_did`), and “Normalized Runtime Accounting and Controlled Lockstep Validation”; `figures/fig2_ablation.pdf`, `fig_scale.pdf`, `fig_means.pdf`.
