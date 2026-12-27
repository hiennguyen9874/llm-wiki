---
type: Concept
title: Pi Roam Runtime Architecture
description: How Pi Roam splits work across browser, server, session workers, and work machines, using Chord remote objects, plugin facets, and role-based permissions.
tags: [ml, agents, coding-agents, pi]
status: stable
created: 2026-12-27
generated: { by: llm-wiki-agent/1, at: 2026-12-27T08:00:00Z }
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
  - id: roam-design
    resource: ../raw/design/index.md
    scope: ../raw/design/
    kind: documentation
    title: Designing Pi Roam plugins (rcarmo/pi-roam-plugins)
---

# Pi Roam Runtime Architecture

[Pi Roam](pi-roam.md) separates the interface, the agent loop, and command execution. A browser connects to a long-running server, which starts a worker process per session when needed. Shell programs run on a work machine under `pi-env`, and model inference runs at the provider. Claims here are **reported** and no code was checked for this wiki. Most come from a third-party author who says they read the source at snapshot `ee5a7742`; a second post adds a few details and a screenshot of a project document.[^roam-teardown][^roam-breakdown]

## Processes (built-in local Runner)

| Part | Where | Role |
| --- | --- | --- |
| Browser | User device | UI, live terminal list and output |
| Pi Server | Host, long-running | Accepts browsers, identity and routing, workspaces and shared objects, starts workers |
| Session Worker | Host, one per active session | Agent loop, model requests, tool logic |
| `pi-env` | Work machine, for example over SSH | Starts and hosts shells and development services |
| Model provider | Cloud or otherwise remote | Inference |

A worker is forked only when its session needs one. In the version read, it exits after 5 minutes idle with no references, calls, jobs, lingering objects, or other work. So closing a tab does not by itself stop work. `pi-roam status` lists the server PID and the session workers.[^roam-teardown]

The author's advice for remote execution is to ask three things separately: where the agent process is, where the command runs, and what context the model sees.[^roam-teardown]

A second author, who also says they read the source, adds two details: a session worker takes about 55 MiB, with no measurement method given, and `pi-env` is a daemon written in Rust that does the shell and SSH execution. The post credits Pi Durable with giving each session its own worker; the teardown has the Pi Server start workers, on demand.[^roam-breakdown][^roam-teardown]

## The base, in a project document

**Observed** in a screenshot of a Markdown file on what appears to be GitHub (last commit `1d0af9b` by badlogic; the file name is not visible). The behavior it describes was not checked.[^roam-breakdown]

- The **base** is `apps/roam/src/`: what must exist before plugins load. Running workers (`runner`) and the owner's `stop` and `apply` (`control`) are themselves plugins.
- Pages and clients reach everything through the server, over WebSocket `/chord` with a sign-in token.
- There is one server per Pi, holding its store, HTTP, every server facet, and the route to session workers. It has one IPC link per worker and relays clients' holds and calls.
- Each session worker is one process with its own lock, store, and worker facets.
- Beside them are a supervisor (see [Pi Roam Terminals and Crash Recovery](pi-roam-terminal-recovery.md)), the `pi-roam` command, and code-mode threads inside a worker.

The document's `apps/roam/` path differs from the `pi-roam/` paths in the teardown. No source says whether this is a rename or a different checkout.[^roam-breakdown][^roam-teardown] A third-party plugin guide also links a host component under `apps/roam/src/api/v1/web/` at tag `v1.11.0` of `earendil-works/pi`; the link was not followed.[^roam-design]

## Chord: objects across processes

Chord is the library that lets browser, server, and worker find objects, call methods, and sync state; the second post describes it as one sync layer over in-process memory, IPC, and WebSocket.[^roam-breakdown] Crash recovery is the job of Pi Durable (see [Pi Roam Terminals and Crash Recovery](pi-roam-terminal-recovery.md)).[^roam-teardown]

- **Contract.** A remote object declares a version, parameters such as `session`, a host address, admission, state, and methods. Parameters, state, and method input and output have schemas, so calls can be validated at runtime across processes. Callers name the object, not a URL.[^roam-teardown]
- **References.** Tools use `get`, which returns once the reference is ready. UIs use `hold`, which returns at once so loading, disconnected, or forbidden states can be drawn. The consumer keeps a synced copy of the state. `release()` ends it, and objects configured with `linger` stay briefly.[^roam-teardown]
- **State kinds.** A *Document* is JSON persisted in transactions; a *Derive* is computed from other state; a *Job* is background work tied to the object, whose crash recovery depends on separate persistence.[^roam-teardown]
- **Two views of one thing.** For terminals, the UI holds `Terminals`, which carries rows and screens, while the agent calls `open`, `send`, and `read` on the stateless `TerminalTools`. Both reach the same `TerminalHost` on the server.[^roam-teardown]

## Plugins as facets

A plugin's code for each kind of host is a **facet**. The terminals plugin has a web facet (panel, commands, tool cards), a worker facet (offers tools to the harness), and a server facet (store, terminal host, the two objects, and the attach socket). Facets register capabilities in a **Registry**, so the app and harness need not import each plugin. A plugin may implement only some facets; the official counter scaffold has web and server only and adds no agent tool.[^roam-teardown]

`pi-roam apply` distributes plugin changes to the affected hosts, including running workers, and lists separately any change that needs a restart of the base.[^roam-teardown] For what plugins can do, see [Pi Roam Plugins and Widgets](pi-roam-plugins-and-widgets.md).

## Harness and sub-agents

The harness plugin in the worker assembles each conversation. Model and working directory come from the session's agent configuration; instructions, skills, tools, and hooks also depend on the things in effect and on plugin contributions. With Code Mode on by default, the model first sees a tool namespace such as `pi__terminals__tools` with a short description and looks up signatures with `api()`.[^roam-teardown]

Each sub-agent has its own conversation and may use its own model, working directory, and tools. The main agent can message, await, stop, or archive sub-agents. All run in the same session worker, so a worker crash affects all of them. Reaching another session's agent goes through the agent-to-agent plugin and depends on agent networks, inbox settings, and permissions.[^roam-teardown]

## Permissions

Two layers apply.[^roam-teardown]

1. **Caller identity (Chord).** The connection side determines the *principal*, so changing a request parameter cannot turn worker B into worker A. Terminal tools admit only the session's own worker. A principal key also separates object instances between callers with identical parameters.
2. **Roles (Roam).** Global, project, and session are **places**; machine configurations, tool switches, and similar objects in them are **things**. People or groups of agents get roles, and each thing declares what a role may do, called a **tick**.

For terminals, a session's main agent and sub-agents count as one party, though their tool lists can be narrowed separately. The server also checks that the agent has Work permission on the target machine. A person needs Read to view and Use to type; the server drops keystrokes from read-only users.[^roam-teardown]

The second post says there are five permission levels, shared by people and agents and enforced when a change is committed. It does not name the levels, and the teardown does not mention a count.[^roam-breakdown][^roam-teardown]

**Synthesis (security):** these checks decide who may reach a machine or terminal. They are not a sandbox for what a command does once it runs (see the limits in [Pi Roam](pi-roam.md)).[^roam-teardown]

## Relationships

- Part of: [Pi Roam](pi-roam.md)
- Uses: Chord for cross-process objects and Pi Durable for task recovery
- Recovery behavior: [Pi Roam Terminals and Crash Recovery](pi-roam-terminal-recovery.md)

## Coverage and limits

The article (Chinese, 2026-12-22) and its ten images were inspected. The diagrams and tables agree with the text on the points recorded; the cover image is decorative. It opens with a hypothetical scenario used to trace calls, not a reported test run. It gives source paths but no repository URL or line numbers, and nothing was executed. Only the built-in local Runner and the terminals plugin are traced in detail, so other runners and plugins may behave differently. The upstream post was not re-fetched.[^roam-teardown]

The second post's Chinese text and both screenshots were inspected. Its repository short link was not resolved. It gives no revision for its own reading of the source, and nothing ties the screenshot's commit to snapshot `ee5a7742`.[^roam-breakdown]

[^roam-teardown]: @chasen_liao, [Pi Roam architecture teardown](../raw/2135194320194179431/index.md), post on X, 2026-12-22, <https://x.com/chasen_liao/status/2135194320194179431>. Locators are section titles: "整体架构" (processes, figure 01); "Chord：跨进程对象与状态同步" through "状态与持久化" (contracts, references, state; figures 02–03); "插件机制：Facet 与 Registry" (figure 04); "Worker、Harness 与子 Agent" (figure 05); "权限与会话隔离"; "源码阅读路线" (snapshot, paths).
[^roam-breakdown]: @xiaomovps, [Pi Roam technical breakdown](../raw/2135538716898914393/index.md), Chinese post on X, 2026-12-23, <https://x.com/xiaomovps/status/2135538716898914393>. Locators: points 1 (processes, memory) and 2 (Chord, permissions), 3 (`pi-env`); [base document screenshot](../raw/2135538716898914393/assets/HaL1IybaQAAu-i_.jpg).
[^roam-design]: rcarmo/pi-roam-plugins, [Designing Pi Roam plugins](../raw/design/index.md), <https://rcarmo.github.io/pi-roam-plugins/design/>, undated. Locator: "Host controls by task", collaborative text row (link target only).
