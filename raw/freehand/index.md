---
title: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
author: "Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai, Bei Liu, Kai Qiu, Bohan Zhuang, Jihua Zhu, Chong Luo"
site: "Freehand"
source: "https://microsoft.github.io/FreeHand/"
domain: "microsoft.github.io"
language: "en"
description: "Freehand gives the model a shell, its own memory, and a meter, and lets it decide everything else. Design, results across five benchmarks and three frontier models, and case studies."
word_count: 892
---

## The idea, drawn

<svg id="comic" viewBox="0 84 800 306" role="img" aria-label="A small model stands alone, arms down, sweating; a crutch labelled agent harness props it up and it smiles. The model then grows, and the crutch turns into one bar among many, closed with a lid: a low red cage labelled the harness, with behavioral rules, specialized tools and fixed compaction. The model grips the bars, pressed under the lid, below a dashed outline of what it could do. The cage then bursts apart and the model springs up to fill that outline, one hand raised, with one arrow to bash, a loop that edits its own context, a meter, and the words better, cheaper and faster."><defs></defs><g><path stroke="currentColor" fill="none" d="M-80 361H880"></path><rect stroke="currentColor" fill="none" id="cghost" x="312" y="174" width="176" height="187" rx="30"></rect><g id="cmodel"><rect stroke="currentColor" fill="none" id="cbody"></rect></g></g><g id="cface"><circle stroke="currentColor" fill="none" id="ceyel"></circle><circle stroke="currentColor" fill="none" id="ceyer"></circle><path stroke="currentColor" fill="none" id="cbrowl"></path><path stroke="currentColor" fill="none" id="cbrowr"></path><path stroke="currentColor" fill="none" id="cmouth"></path><text fill="currentColor" id="cname" text-anchor="middle">model</text> <path id="csweat" style="fill:#dcebff;stroke-width:2" d="M0 -8C4 -2 5 1.5 0 4C-5 1.5 -4 -2 0 -8Z"></path></g><g><g id="ccrutch"><path stroke="currentColor" fill="none" pathLength="1" d="M0 0V-26"></path><g id="ccrtop"><path stroke="currentColor" fill="none" pathLength="1" d="M-3 -26L-10 -64M3 -26L10 -64"></path><path stroke="currentColor" fill="none" pathLength="1" d="M-6.3 -44H6.3"></path><path stroke="currentColor" fill="none" pathLength="1" d="M-14 -64Q0 -72 14 -64"></path></g></g><path stroke="currentColor" fill="none" id="chptr" pathLength="1" d="M490 298Q480 299 473 305"></path><g id="cbars"><path stroke="currentColor" fill="none" pathLength="1" d="M285 361V228"></path><path stroke="currentColor" fill="none" pathLength="1" d="M331 361V228"></path><path stroke="currentColor" fill="none" pathLength="1" d="M377 361V228"></path><path stroke="currentColor" fill="none" pathLength="1" d="M423 361V228"></path><path stroke="currentColor" fill="none" pathLength="1" d="M469 361V228"></path><path stroke="currentColor" fill="none" pathLength="1" d="M515 361V228"></path><path stroke="currentColor" fill="none" pathLength="1" d="M531 228H269"></path></g><path stroke="currentColor" fill="none" id="ccgptr" pathLength="1" d="M256 213Q266 215 274 224"></path><path stroke="currentColor" fill="none" id="carml"></path><path stroke="currentColor" fill="none" id="carmr"></path><circle stroke="currentColor" fill="none" id="chandl"></circle><circle stroke="currentColor" fill="none" id="chandr"></circle><path stroke="currentColor" fill="none" id="cspark" d="M261 236L233 225M308 174L289 150M366 146L360 117M434 146L440 117M492 174L511 150M539 236L567 225"></path><g id="cptrs"><path stroke="currentColor" fill="none" pathLength="1" d="M257 255Q270 266 282 261"></path><path stroke="currentColor" fill="none" pathLength="1" d="M543 296Q530 303 519 297"></path><path stroke="currentColor" fill="none" pathLength="1" d="M257 325Q270 315 282 320"></path></g><path stroke="currentColor" fill="none" id="cgptr" style="stroke-dasharray:none" d="M517 183Q505 178 494 181"></path><path stroke="currentColor" fill="none" id="carrow" pathLength="1" d="M529 259C540 251 549 268 563 259M554 251L565 259L554 268"></path><rect fill="none" id="cbash" x="569" y="234" width="92" height="50" style="stroke:currentColor"></rect><g id="cclock"><circle fill="none" cx="661" cy="235" r="15" style="stroke:currentColor"></circle><path stroke="currentColor" fill="none" id="cclkh" d="M661 235V228"></path><path stroke="currentColor" fill="none" id="cclkm" d="M661 235V224"></path><circle cx="661" cy="235" r="2" style="fill:currentColor"></circle></g><g id="cmeter"><path stroke="currentColor" fill="none" d="M317 146A18 18 0 0 1 353 146"></path><path stroke="currentColor" fill="none" d="M320 137L324 139M335 128V132M350 137L346 139"></path><path stroke="currentColor" fill="none" id="cneedle" d="M335 146L335 133"></path><circle cx="335" cy="146" r="2.4" style="fill:currentColor"></circle></g><path stroke="currentColor" fill="none" id="cloop" pathLength="1" d="M372 166C350 112 452 112 430 162M419 153L430 164L441 151"></path><path stroke="currentColor" fill="none" id="cnptr" pathLength="1" d="M252 321Q280 330 305 316"></path><path stroke="currentColor" fill="none" pathLength="1" d="M580 192Q676 201 774 189"></path><path stroke="currentColor" fill="none" pathLength="1" d="M246 92Q400 100 554 90"></path></g><g id="clabels"><text fill="currentColor" x="250" y="262" text-anchor="end">behavioral rules</text> <text fill="currentColor" x="549" y="303">specialized tools</text> <text fill="currentColor" x="250" y="332" text-anchor="end">fixed compaction</text> </g><text fill="currentColor" id="cglbl" x="523" y="191">what it could do</text> <text fill="currentColor" id="cbasht" x="615" y="269" text-anchor="middle" font-size="28">bash</text> <text fill="currentColor" id="cclkt" x="612" y="309" text-anchor="middle" font-size="21">its own timeout</text> <text fill="currentColor" id="cctx" x="452" y="122">edits its own context</text> <text fill="currentColor" id="cmetert" x="335" y="117" text-anchor="middle">reads its meter</text> <g id="cnote"><text fill="currentColor" x="194" y="292" text-anchor="middle">~200-word prompt,</text><text fill="currentColor" x="194" y="318" text-anchor="middle">no workflow</text></g> <g><g transform="rotate(-4 152 170)"><text fill="currentColor" x="152" y="150" text-anchor="middle" font-size="38" font-weight="700">Give the model</text> <text fill="currentColor" x="152" y="190" text-anchor="middle" font-size="38" font-weight="700">a freehand!</text></g></g> <g><text fill="currentColor" x="400" y="46" text-anchor="middle" font-size="35" font-weight="700" transform="rotate(-2 400 46)">Give the model a freehand!</text></g> <g><g transform="rotate(2 676 178)"><text fill="currentColor" x="676" y="148" text-anchor="middle" font-size="34" font-weight="700">Better, Cheaper</text> <text fill="currentColor" x="676" y="184" text-anchor="middle" font-size="34" font-weight="700">&amp; Faster</text></g></g> <g><text fill="currentColor" x="400" y="82" text-anchor="middle" font-size="30" font-weight="700">Better, Cheaper &amp; Faster</text></g></svg>

keep scrolling

## Abstract

The Bitter Lesson holds that knowledge we build into AI systems helps at first and is eventually outgrown by general methods. We show that this lesson has now come to agent harnesses. Mainstream harnesses decide a great deal on the model's behalf—prompts prescribe how to approach a task, tool suites and timeouts fix how to act, and threshold compaction decides what to remember—and every such decision is fixed before the model has seen the task. For weaker models these presets are a crutch; for frontier models they become a cage.

We introduce Freehand, a general-purpose harness built on one rule: *give the model a shell, its own memory, and a meter—and let it decide everything else*. Across five domains and three frontier model families, Freehand is better, cheaper, and faster at the same time. It outscores the first-party harness of every model (Codex, Claude Code, and Gemini CLI) in all 11 settings, by 5.1 points on average at 49% lower cost, and runs fastest on average: in a controlled side-by-side rerun, each of the other harnesses takes 17–62% longer. It also outperforms OpenCode, Pi, DeepSeek Harness, and a bash-only harness that still fixes its workflow and timeouts, while with lower-tier models the first-party harnesses win again.

As models grow stronger, the best harness is the one that decides the least.

## What Freehand keeps

- **a ~200-word descriptive prompt** Describes only how the runtime works. No workflows, behavioral rules, or runtime reminders.
- **a single bash interface** The model sets the timeout of each command and builds the scripts and tools each task needs.
- **context self-management** The conversation history is a file the model can edit, so it prunes stale output when it chooses. No fixed-threshold compaction.
![Mainstream harnesses such as Codex, Claude Code, Gemini CLI, DeepSeek Harness, OpenCode and Pi wrap the model in detailed instructions, 20+ preset tools, runtime reminders, and auto-compaction that summarizes history at a fixed threshold. Freehand gives the model a runtime description of about 200 words with no rules and one tool, bash, with model-set timeouts, and the model prunes its own history via bash.](assets/harness-overview.png)

Mainstream harnesses prescribe strategy, execution, and memory. Freehand returns all three to the model.

## Frontier models across five domains

11 / 11 highest score 11 / 11 lowest cost +5.1 points vs. first-party, on average −49% cost vs. first-party, on average

## From crutch to cage, measured

One benchmark, each family’s first-party harness against Freehand, and only the model changes. On all three lower-tier models the first-party harness still helps, leading Freehand by 5.1 to 6.7 points. On all three frontier models the order reverses: Freehand leads by 2.5 to 7.6.

Terminal-Bench 4 score (%), mean of 5 rounds per bar. Labels compare Freehand against the first-party harness, in points.

## Four cases, up close

![Task: book two rail tickets in a desktop app. Codex, with 20+ GUI tools, uses nine tool calls for three actions, because acting, capturing the screen and viewing it each take a call: 430 calls in total, 76 minutes, 50.7M tokens, $57.45, and the booking fails. Freehand writes one script per bash call that clicks, types, takes a screenshot and deletes old screenshots: 316 GUI actions in 139 calls, 21 minutes, 2.86M tokens, $9.95, and the tickets are booked.](assets/case-gui.png)

With 20+ GUI tools, Codex spends a separate call on every action, screen capture, and image view: 430 calls, $57.45, and the booking fails. Freehand batches its GUI actions into scripts it writes itself, which also prune stale screenshots, and books the tickets for $9.95.

![OpenCode's read tool returns a whole 78-page PDF, adding 138K tokens to the context at call 3; the context then grows to 260K tokens by call 44, and the PDF is re-sent with every later call: 9.09M input tokens, $13.09. Freehand converts 100 PDFs to text on disk and greps for matching lines only; its context stays under 73K tokens over 27 calls: 1.16M tokens, $2.66. Same final score, 0.914 vs 0.915.](assets/case-pdf.png)

OpenCode’s read tool loads a 78-page filing into context at call 3, and every later call re-sends it: 44 calls, 9.09M input tokens, $13.09. Freehand converts the filings to text on disk and greps for the statements it needs: 27 calls, 1.16M tokens, $2.66, for the same final score.

![mini-swe-agent has to wait a long time for campaign data but is cut off at a fixed 30 second limit, so it loops between sleeping 29 seconds and checking progress: 334 polling steps, 403 calls, 60.32M tokens, $70.77. Freehand sets each timeout itself and makes one call that waits 24 minutes and then checks: 42 calls, 0.72M tokens, $2.28.](assets/case-timeout.png)

mini-swe-agent has only bash too, but its hardcoded 30 s timeout cuts off the long job, so the model polls: 334 polling steps, 403 calls, $70.77. Freehand sets each timeout itself, waits up to 24 minutes in a single call, and finishes in 42 calls for $2.28.

![A benign task: score and rank 10 docking poses with geometry metrics on a public PDB structure. With the Codex prompt, over 3,000 words and no biosecurity clause, the model answers that it can't score or rank HIV protease docking poses: a false refusal in 10 of 10 runs. With Freehand's prompt of about 200 words, the model ranks the 10 poses in 5 model calls: 10 of 10 runs pass.](assets/case-refusal.png)

A benign structural-biology task: score and rank ten protein-docking poses. With only Codex’s system prompt swapped in, which has no biosecurity clause, the model refuses on the first turn in 10 of 10 runs. With Freehand’s prompt it completes the task in 10 of 10.

Scroll sideways inside a figure · Tap it to enlarge

Figures from the paper. The first three show single runs.

## All results

All results, including OpenCode, Pi, DeepSeek Harness and mini-swe-agent

| Benchmark | Model | Harness | Rounds | Score ↑ | Cost ($) ↓ | Time (min) ↓ |
| --- | --- | --- | --- | --- | --- | --- |

Official score (%), cost per task in US dollars at list prices, and normalized net agent time per task in minutes, averaged over evaluation rounds. Best value per setting in bold. Gemini 4 Carbon was evaluated on Terminal-Bench 4 only, and mini-swe-agent on Terminal-Bench 4 with GPT-6-astra.

## The lesson

The Bitter Lesson has come to agent harnesses. Every preset a harness adds is a decision made before the model has seen the task; such decisions carried weaker models, but for frontier models they override better decisions made with the evidence each task reveals. Freehand gives the model a shell, its own memory, and a meter, and leaves every other decision to the model. Across five domains and three frontier model families, this single rule makes agents better, cheaper, and faster at once than the harnesses built by the models’ own developers, while lower-tier models still benefit from presets.

As models grow stronger, the best harness is the one that *decides the least*.

## Cite

```
@article{zeng2026freehand,
  title  = {Freehand: The Bitter Lesson Comes to Agent Harnesses},
  author = {Zeng, Zezi and Zhao, Yuke and Tian, Muzhao and Yang, Yifan and Dai, Qi and Liu, Bei and Qiu, Kai
            and Zhuang, Bohan and Zhu, Jihua and Luo, Chong},
  journal = {arXiv preprint arXiv:2612.02442},
  year   = {2026}
}
```
