---
title: "Let the Model Manage Its Own Context. It Scores Higher on Fewer Tokens"
author: "Blockframe Labs Content Team"
site: "BlockFrame Labs"
published: 2026-11-29
source: "https://www.blockframe.cloud/blog/let-the-model-manage-its-own-context-it-scores-higher-on-fewer-tokens"
domain: "blockframe.cloud"
language: "en"
description: "NVIDIA's NOOA harness hands the model a context API and lets it decide what to compact. GPT-6.1 Sol nearly tripled its score at a tight 32K budget, and Kimi used 41 percent fewer tokens. The catch is that models differ wildly in how they use the freedom, and some panic and prune too early."
word_count: 1021
---

1. [Home](https://www.blockframe.cloud/)
2. /
3. [Blogs](https://www.blockframe.cloud/blogs)
4. /
5. [Educational](https://www.blockframe.cloud/blogs/category/educational)
6. /
7. Let the Model Manage Its Own Context. It Scores Higher on Fewer Tokens

On this page

BlockFrame Wire

#### Get Daily AI Trends

Weekly breakdowns of autonomous agents and live benchmarks.

Subscribe Free

![](assets/image-proxy.webp)

---

## What the harness does today

Every coding agent eventually runs out of room. The history of tool calls, outputs and model turns keeps growing until it fills the context window, and the longer the history gets, the harder it is for the model to find the relevant information. Most harnesses handle this automatically: when context usage crosses a threshold, the harness summarizes the history, a step called compaction, and the model only writes the summary.

That is simple, and it is lossy. A summary written by a heuristic policy can drop the one detail the task actually needs, and the model has no say in what survives. The paper calls this failure mode context rot.

## What model-driven means

The alternative is to hand the decision to the model. In NOOA, NVIDIA's open source agent harness, the model gets a context API with a collapse call. It can inspect its history, replace a range of events with a summary, and later retrieve the originals by tag, since compacted events are archived rather than deleted. The model also sees a live context-usage indicator and a warning as the window fills.

The paper asks whether current models can manage their own context, and whether it helps.

## The headline numbers

The team tested GPT-6.1 Sol, Kimi K3, DeepSeek V4 Pro and Claude Opus 5.5 on two benchmarks: OfficeQA Pro v2, 90 questions about US federal receipts and expenditures answered by searching and reading a large document corpus, and MLE-bench Lite, 22 Kaggle competitions. They swept context budgets from 8K to 512K tokens, shrinking the budget to simulate longer tasks.

At a 32K budget on OfficeQA Pro v2, GPT-6.1 Sol nearly tripled its score under model-driven management, from 21 percent to 56 percent. Kimi K3, at the same budget, processed 41 percent fewer cumulative input tokens, 36 million against 62 million, and scored slightly higher, 43 percent against 41 percent. On MLE-bench Lite the effect was much smaller, probably because those tasks need far less context.

## Not every model gets it

The same API, the same instructions, and the models behave nothing alike. GPT, Kimi and DeepSeek call the context API in 42 to 53 percent of tasks. Opus reaches for it in only 4 percent. When GPT compacts, the request shrinks by a median of 3.7 times. Kimi manages 2.1 times, DeepSeek 1.8 times, Opus 1.5 times. GPT also goes back for archived content after 19 percent of its compactions, against 7 percent for Kimi and 3 percent for DeepSeek.

At a 64K budget, when the first context-pressure warning arrives, Opus mostly acknowledges it and wraps up, returning an answer instead of continuing. GPT reads the API docs before compacting in 69 percent of episodes. DeepSeek inspects the event history first in 46 percent. Kimi compacts straight away in 49 percent. The paper conjectures training explains part of this.

## Context anxiety is real, and it costs points

Even models that use the API can compact more aggressively than they need to, keeping context small while space remains. The paper calls this context anxiety. With the instruction to consider compacting only at 85 percent usage, most models wait until they are close to that point. Remove the instruction and the behavior changes sharply: Kimi's median first compaction drops from about 84 percent of the budget to 29 percent at 128K, DeepSeek's from 83 percent to 40 percent at 256K, and Opus starts compacting regularly at a median of 16 percent at 128K.

Pruning early is not free. At budgets of 128K and above, the variants without the timing instruction score about 8 points below the harness baseline for Kimi and DeepSeek. Kimi K3 is trained with penalties for overly long rollouts, which may teach it to economize even when space remains.

## Shorter is not automatically cheaper

Inference engines avoid reprocessing the prompt on every turn by reusing cached computation, the KV cache, for the prefix of the prompt that has not changed. Editing the context keeps that cache valid up to the edit, but invalidates everything after it, even text that did not change. A shorter context is not automatically a cheaper one.

The paper pairs NOOA's context API with a suffix KV reuse prototype in the SGLang serving engine, using Qwen3.6-27B. It reuses the KV cache of unchanged suffix text after an edit instead of recomputing it. Across three benchmarks it cut prefill compute by 4 to 15 percent per request compared with standard prefix caching, with no measurable change in task accuracy. Savings were largest on OfficeQA Pro, where the surviving suffix is about 10,000 tokens, roughly 60 percent of the prompt.

## What this means for your agent stack

Model-driven context management is not a prompt trick. It is a capability that has to be trained into the model and supported by the serving engine, and the paper's own caveats set the limits: 90 questions and 22 competitions is a small evidence base, shrinking the budget only simulates long tasks, and the KV reuse result comes from one open model in one engine, measured on prefill compute rather than end-to-end latency or cost.

The direction is clear enough to act on. If you run agents on long tasks, check whether your harness lets the model manage its own context, and whether your serving layer reuses cache across edits. The window is a budget. The question is who spends it, and right now the model spends it better than the harness does, as long as someone teaches it when to stop pruning.

CT

Blockframe Labs Content Team

The content team at BlockFrame Labs writes about AI systems and services we actually ship: automation pipelines, agent infrastructure, and the web engineering behind them. Every guide comes from a system running in production.

Work with us

This blog runs itself. Our Blog OS publishes daily from Notion with zero manual edits, and we build the same system for clients.
