---
title: "Letting Models Manage Their Own Context: Where We Stand"
site: "academy.dair.ai"
source: "https://academy.dair.ai/papers/letting-models-manage-their-own-context-where-we-stand-2611.34147"
domain: "academy.dair.ai"
language: "en"
description: "Alessio Devoto, Tara Safavi, Paul Furgale, Ricardo Silveira Cabral and colleagues give models a context API inside NOOA, NVIDIA's open source agent harness, so"
word_count: 453
---

First page ![Letting Models Manage Their Own Context: Where We Stand](assets/image.png) The curator’s take

Alessio Devoto, Tara Safavi, Paul Furgale, Ricardo Silveira Cabral and colleagues give models a context API inside NOOA, NVIDIA's open source agent harness, so the model decides when and what to compact, and compare this with harness-triggered compaction across budgets from 8K to 512K tokens.

## Ask this paper

Key points01

Two strategies: In the harness-driven baseline, a model is asked to summarize once usage crosses 80%, and the initial instructions and the 10 most recent events stay verbatim. In the model-driven setup, the model picks a span of events, writes its own summary, and moves the originals to an archive by tag.

02

Results: Models that use the context API effectively reach higher accuracy, and the gains are largest at tight budgets. At a 32K budget, GPT 6.1 goes from 21% to 56% on OfficeQA Pro v2, and Kimi improves accuracy with up to 41% fewer input tokens.

03

Models behave differently: Models vary widely in how often they call the API, how much they compact, and when they start compacting. Small prompt changes shift that timing.

04

Serving cost: Inference engines can make these edits cheaper. Reusing the KV cache of the unchanged suffix after an edit cuts prefill compute by up to 15% per request with no measurable change in accuracy. The authors propose a co-design where models are trained to manage their own context and inference engines support KV cache editing.

Abstract

Agent harnesses today manage context on the model's behalf: when the window fills, the harness triggers a compaction that summarizes the history. We study the alternative, \\emph{model-driven} context management, in which the model itself decides when and what to compact through a context API. We gave models control over their own context in \\nooa, NVIDIA's open source agent harness, and compared the two strategies on document research and machine learning engineering across context budgets from 8K to 512K tokens. Models that use the context API effectively reach higher accuracy, often with fewer input tokens, especially at tight budgets: \\textbf{GPT 6.1 nearly triples its score at a 32K budget} on OfficeQA Pro v2 (21\\%~$\\rightarrow$~56\\%), and \\textbf{Kimi gains with up to 41\\% fewer input tokens}. Models differ widely, however, in how often they use the API, how aggressively they compact, and when they start compacting, and prompt changes shift that timing. Finally, we show that \\textbf{inference engines can make model-driven edits cheaper}: by reusing the KV cache of the unchanged suffix after an edit, \\textbf{we cut prefill compute by up to 15\\% per request with no measurable change in accuracy}. Together, these results point to a new co-design frontier: models trained to manage their own context, served by inference engines that support KV cache editing.
