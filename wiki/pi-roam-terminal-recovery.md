---
type: Concept
title: Pi Roam Terminals and Crash Recovery
description: What survives closed tabs, worker crashes, server restarts, and lost machines in Pi Roam, and how terminal tool replay avoids running a command twice.
tags: [ml, agents, coding-agents, pi]
status: stable
created: 2026-12-27
generated: { by: llm-wiki-agent/1, at: 2026-12-27T07:32:00Z }
stale_after: 2027-03-27
sources:
  - id: roam-teardown
    resource: ../raw/2135194320194179431/index.md
    scope: ../raw/2135194320194179431/
    kind: article
    revision: "Pi Roam runtime snapshot ee5a7742"
    title: "Pi 官方做了一个 Agentic OS (Pi Roam architecture teardown, @chasen_liao)"
  - id: roam-breakdown
    resource: ../raw/2135538716898914393/index.md
    scope: ../raw/2135538716898914393/
    kind: social-post
    title: "Post by @xiaomovps on X: Pi Roam technical breakdown"
---

# Pi Roam Terminals and Crash Recovery

In [Pi Roam](pi-roam.md), an interactive terminal is hosted by `pi-env` on the work machine, so its program can outlive the browser tab, the session worker, and a server restart. Whether a tool call can safely run again after a crash depends on the tool's own implementation. This is **reported**, mainly from a third-party reading of the source at snapshot `ee5a7742`; no failure was reproduced.[^roam-teardown]

## What happens on failure

| Event | Effect |
| --- | --- |
| Browser closed | Another device lists the terminals again and opens its own connection |
| Worker crashes | A new worker resumes the task; replay depends on the tool's declaration and implementation |
| Pi Server restarts | The old workers stop; the server tries to reattach to remote programs from its terminal records |
| SSH work machine briefly unreachable | Reconnection is attempted if the remote program still exists |
| Remote machine powered off | The process is gone, and no checkpoint can make it continue |
| Session archived or removed | Its terminal programs are terminated |

Source for the table.[^roam-teardown]

## Restarting a crashed server

A project document shown in a screenshot (commit `1d0af9b`) describes a supervisor, `src/supervisor.ts`, that restarts a crashed **background** server:[^roam-breakdown]

| Case | Restart |
| --- | --- |
| Crashes in a row | Delay starts at 1 s and doubles, up to 30 s |
| Server asked for a restart | At once |
| A start dies before serving, after an earlier one had served | Retries after 1, 2, 4, 8, and 16 s, then gives up |

The behavior was not tested.[^roam-breakdown]

## Durable tasks and replay

Pi Durable treats the path from input to final answer as a *Run* made of *Tasks* such as `pi.generation` and `pi.tool`, each a state machine with checkpoints. A crash during generation marks the request failed, to be retried by policy. A crash during a tool is harder because a side effect may already have happened. Durable records the intent before running a tool. On recovery, only tools declared `replay: "safe"` run again; others give the model an `interrupted` error with any committed partial output.[^roam-teardown]

The terminal `open` tool is declared safe and passes `callKey(api.taskId)` to the server, which opens the terminal under `host.once` and then waits for output with `readAfter` as a separate step.[^roam-teardown]

| Failure | Result of replaying `open` |
| --- | --- |
| Worker only | Waits for the first open to finish, or reuses the saved terminal ID and reads its output |
| Server too, with the open started but no saved result and its host gone | Refused; the caller is told to check with `list` or `read` |
| Model calls `open` again after an error | New task and new key, so **nothing prevents a second run** |

Source for the table.[^roam-teardown]

This guarantee belongs to the terminals plugin. Ordinary one-off commands usually go through `bash`, and the terminal's keep-alive behavior should not be assumed for them.[^roam-teardown]

## Reattaching and persistence

The page holds `Terminals`, calls `attach` with a terminal ID, receives a one-time address, and opens a dedicated WebSocket. The server sends a screen snapshot first, then incremental output; users with input permission can send keys back.[^roam-teardown]

The store keeps the terminals of each session and the call keys, not titles, sizes, or live output. After a server restart, it rebuilds each screen by replaying from offset 0 whatever output the work machine **still retains**. After a short SSH break with the original host alive, it resumes from the last position. A restored screen is therefore not proof that the full log is kept.[^roam-teardown]

## Practical guidance

If an agent seems stuck starting a service, open the terminal list first and check the logs and the port before letting it run the command again.[^roam-teardown]

**Synthesis:** a tool author should not treat `replay: "safe"` as a label alone. It needs a stable call key, a way to recognize an earlier call, and a defined refusal when the outcome is unknown.[^roam-teardown]

## Relationships

- Part of: [Pi Roam](pi-roam.md)
- Depends on: [Pi Roam Runtime Architecture](pi-roam-runtime-architecture.md) for processes and Chord objects

## Coverage and limits

The article and its diagrams were inspected; no code was read or run for this wiki. The article does not say how much output `pi-env` retains, or what happens when `pi-env` itself restarts. Its scenario is illustrative.[^roam-teardown]

[^roam-teardown]: @chasen_liao, [Pi Roam architecture teardown](../raw/2135194320194179431/index.md), post on X, 2026-12-22, <https://x.com/chasen_liao/status/2135194320194179431>. Locators are section titles: "Durable：任务持久化与崩溃恢复"; "工具重放与防重复执行" (figure 06); "终端重连与故障恢复" (figure 07, failure table, archiving, guidance); "Worker、Harness 与子 Agent" (`bash` versus terminals); "状态与持久化" (store contents).
[^roam-breakdown]: @xiaomovps, [Pi Roam technical breakdown](../raw/2135538716898914393/index.md), Chinese post on X, 2026-12-23, <https://x.com/xiaomovps/status/2135538716898914393>. Locators: [base document screenshot](../raw/2135538716898914393/assets/HaL1IybaQAAu-i_.jpg), paragraph below the process diagram.
