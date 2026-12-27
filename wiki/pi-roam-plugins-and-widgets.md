---
type: Concept
title: Pi Roam Plugins and Widgets
description: How Pi Roam is extended with session widgets and instance plugins, including a demonstrated Kanban board that starts agent sessions.
tags: [ml, agents, coding-agents, pi]
status: stable
created: 2026-12-27
generated: { by: llm-wiki-agent/1, at: 2026-12-27T08:00:00Z }
stale_after: 2027-03-27
sources:
  - id: roam-walkthrough
    resource: "../raw/Pi Roam Plugin Walkthrough.md"
    kind: transcript
    title: Pi Roam Plugin Walkthrough (demo transcript)
  - id: roam-demo
    resource: "../raw/Meet Pi Roam.md"
    kind: transcript
    title: Meet Pi Roam (demo transcript)
  - id: roam-review
    resource: "../raw/Pi Roam is INSANE (All AI labs will steal it).md"
    kind: transcript
    title: Pi Roam is INSANE (video transcript)
  - id: roam-comparison
    resource: "../raw/Pi Roam is SO MUCH Better Than You Think! (vs T3, Orca).md"
    kind: transcript
    title: Pi Roam is SO MUCH Better Than You Think! (vs T3, Orca) (video transcript)
  - id: roam-overview
    resource: "../raw/Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant.md"
    kind: transcript
    title: "Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant (video transcript)"
  - id: roam-teardown
    resource: ../raw/2135194320194179431/index.md
    scope: ../raw/2135194320194179431/
    kind: article
    revision: "Pi Roam runtime snapshot ee5a7742"
    title: "Pi 官方做了一个 Agentic OS (Pi Roam architecture teardown, @chasen_liao)"
  - id: roam-handson
    resource: ../raw/2135297519722615038/index.md
    scope: ../raw/2135297519722615038/
    kind: social-post
    title: "Post by @zujingpgg on X: running Pi Roam on a headless Ubuntu server"
  - id: roam-breakdown
    resource: ../raw/2135538716898914393/index.md
    scope: ../raw/2135538716898914393/
    kind: social-post
    title: "Post by @xiaomovps on X: Pi Roam technical breakdown"
  - id: roam-styles
    resource: ../raw/2136693522631950753/index.md
    scope: ../raw/2136693522631950753/
    kind: social-post
    title: "Post by @xiaomovps on X: how Armin and Mario use Pi Roam"
  - id: roam-design
    resource: ../raw/design/index.md
    scope: ../raw/design/
    kind: documentation
    title: Designing Pi Roam plugins (rcarmo/pi-roam-plugins)
---

# Pi Roam Plugins and Widgets

[Pi Roam](pi-roam.md) can be extended at two weights: a widget, a small and fairly disposable HTML page used within a session, and a plugin, a reusable addition to the instance. The agent can build both on request. Everything here is **reported**, mostly from narrated demos, unless labeled otherwise, and was not independently checked.[^roam-walkthrough]

## Widget or plugin

| | Widget | Plugin |
| --- | --- | --- |
| What it is | Small HTML page shown in a side panel | Contribution to the Roam instance |
| Typical scope | A session; the presenter thinks workspace use unlikely | Instance-wide, and can be added to a workspace |
| Suited to | Throwaway, simple automation that needs interaction with the agent | Things you want to reuse |

Plugins are listed in global settings, both built-in and self-made, and can be turned off. They can contribute agent tools, model providers, settings, and items in sessions or the sidebar. MCP support is itself a plugin.[^roam-walkthrough] Plugins can act in the UI, the harness, or both.[^roam-demo]

A further video agrees that plugins are available in all sessions, while a widget belongs to a single one; its example is a disk-space widget in the right sidebar.[^roam-overview]

A third-party code walkthrough reports that a plugin is split into *facets* for the browser, server, and session worker, and that `pi-roam apply` distributes changes to them; see [Pi Roam Runtime Architecture](pi-roam-runtime-architecture.md).[^roam-teardown]

A post by an author who says they read the source adds that plugins are assembled in TypeScript, that widgets are iframes, and that the agent can change tools, models, widgets, and the interface on the spot.[^roam-breakdown]

## Self-made plugin examples

The overview video's presenter shows plugins the agent built on request:[^roam-overview]

- **Disk cleanup.** Opened from a plus button into a side chat; it scans the downloads folder for files to delete.
- **Night shift.** Several agents on different machines compose music in one session (see [Pi Roam](pi-roam.md)).
- **Others.** A cost monitor, a microphone (the presenter says the app ships without one), and a small Santa icon in the top left.

The presenter's point is that a missing feature or disliked part of the UI can be changed by asking the agent.[^roam-overview]

## Widgets as input to the agent

A widget can send messages back into its session. In the demo, a hello-world widget gained yes and no buttons that did this. It is multiplayer aware: the person who clicks is the sender of the message. A second participant, who joined by share link without an account, clicked yes and was identified by the name they had entered.[^roam-walkthrough] An earlier demo built a two-player tic-tac-toe game as a widget.[^roam-demo]

A separate video shows conflicting feedback arriving this way: the host clicked "looks good" and a link guest clicked "needs work" on the same widget, and both reached the one chat. It does not show how the agent reconciles them.[^roam-review]

**Synthesis (security):** a widget click by a link guest reaches the agent as that guest's message. Since [Pi Roam](pi-roam.md) does not yet sandbox the shell, share such a session only with people you would trust with the machine.[^roam-walkthrough]

## Example: shared counter

A user asked for a native HTML widget, "Roam Counter", with a large number, +1, −1 and reset buttons, an online count, light and dark modes, `pi.state` for persistence and live multi-user sync, and `pi.presence` for who is online. A second participant who joined by share link changed the same number in real time.[^roam-handson]

**Observed** in the screenshots: the widget opens beside the chat with a version selector ("Version 1"), and the agent reports every requirement done. An incognito browser view shows the widget on its own page with "2 online"; the app view shows "1 online". Persistence and dark mode are not shown, and the widget code was not inspected.[^roam-handson]

The same user highlights that the agent understands the interfaces it generates, so features and interactions can be changed by continuing the conversation. Sharing a single widget worked, but its entry point was hard to find.[^roam-handson]

## Example: Kanban board that starts agents

The presenter asked the agent (running a Mistral model) to build a plugin for a project workspace, and to discuss the design before implementing it.[^roam-walkthrough]

**Requested:**

- Three columns: backlog, in work, done.
- Dragging a card from backlog to work starts a new session on it.
- On completion the card moves to done and the work is committed.
- No worktrees or sandboxes, to keep the demo simple.

**Shown:** the presenter said the agent had somewhat misunderstood the task. The board still worked in this form: clicking start on a card moved it to work and opened a new session with the card's instruction, the card linked to that session, and it later moved to done. Two cards were run one after the other against a small snake game.[^roam-walkthrough]

**Not established:** whether drag and drop worked, and whether the commits were reliably made. For the second card the presenter first saw no commit, then guessed that one had been made.[^roam-walkthrough]

**Synthesis:** without worktrees, cards run in parallel would edit the same folder and could mix each other's changes into commits. The demo did not try this.[^roam-walkthrough]

A later post reports that Armin built his own board, Kanbanestrator, as a personal demo with no public repository, and that Mario instead has sub-agents keep a progress widget up to date. Both are covered in [Pi Roam Agent Orchestration](pi-roam-agent-orchestration.md).[^roam-styles]

## Community plugins and design guidance

A third-party repository, `rcarmo/pi-roam-plugins`, collects plugins and publishes interface guidance for authors; see [Pi Roam Community Plugin Catalogue](pi-roam-community-plugin-catalogue.md) and [Pi Roam Plugin UI Design](pi-roam-plugin-ui-design.md).[^roam-design]

## Changing the app itself

The comparison video presents Roam as a small core on which nearly everything else can be adjusted. Its presenter shows:[^roam-comparison]

- A voice mode with a microphone control, which was not there originally and which the presenter asked the agent to add.
- A self-built "mission control" that monitors the presenter's courses and websites, including how many people are learning at the same time, on a map.
- Appearance settings, such as a Christmas look and moving the sidebar to the other side. The video does not say whether these are built in or agent-made.

## Collaborating on a board through a guest link

The same video shows a guest, joining in a browser as a designer, working on the host's Kanban board. The guest changes a card's state (one is called "in review"), assigns it to another agent, and starts that agent; the host's view shows it in progress.[^roam-comparison] It does not say what role or rights the guest had, or whether this board is related to the one above.[^roam-comparison]

**Synthesis (security):** a guest who can start agents from a plugin can indirectly use the unsandboxed machine described in [Pi Roam](pi-roam.md).[^roam-comparison]

## Limits

- A disk cleanup plugin acts on real files on an unsandboxed machine. **Synthesis:** review what it proposes to delete; the video shows scanning, not safeguards.[^roam-overview]
- Building and sharing plugins is very much work in progress, according to the presenter.[^roam-walkthrough]
- Roam had no browser at the time of the walkthrough, so the presenter opened the HTML game in a separate one.[^roam-walkthrough] A later screenshot shows a browser pane shared by the user and Pi, and work on a "Browser plugin"; the sources do not say when it shipped or whether it is built in.[^roam-styles]

## Relationships

- Part of: [Pi Roam](pi-roam.md)

## Coverage and limits

The hands-on post was used here for the shared counter; its coverage is recorded in [Pi Roam](pi-roam.md).[^roam-handson]

The comparison video transcript was used here for self-made changes and the shared board; its other findings are in [Pi Roam](pi-roam.md). It has no timestamps, and the video was not available. "PyRoam" and "Pyrom" are read as Pi Roam (**synthesis**).[^roam-comparison]

The video transcript was used here only for its widget feedback demo; its other findings are in [Pi Roam](pi-roam.md). It has no timestamps, and the video was not available.[^roam-review]

The overview video transcript was used here for plugin and widget scope and self-made plugins; its other findings are in [Pi Roam](pi-roam.md) and [Pi Radius](pi-radius.md). It has no timestamps, and the video was not available.[^roam-overview]

The full walkthrough text was read. It names no presenter, date, or URL, has no timestamps, and the video was not available, so on-screen results are known only from the narration. No plugin code was inspected or run.

Speech-to-text garbles names and words: "Pyrol" and "PyROM" are read as Pi Roam, and "comments" as commits where Git is discussed. These readings are **synthesis**. Unclear remarks, such as one about uploading a picture, were left out.

[^roam-walkthrough]: [Pi Roam Plugin Walkthrough](../raw/Pi%20Roam%20Plugin%20Walkthrough.md), demo transcript, undated. No timestamps, so locators are opening phrases: "relationship of plugins" (settings, contributions); "what widgets are" (widgets, share link, sender identity); "what I want to build in this demo" (Kanban request); "there's no browser today"; "So we have a proposal here" (Kanban result); "The last thing I want to say" (work in progress).
[^roam-demo]: Armin, [Meet Pi Roam](../raw/Meet%20Pi%20Roam.md), demo transcript, undated. Locators: "build me a little tic-tac-toe game" (widget); "plugins can exist both in the UI" (plugin reach).
[^roam-review]: [Pi Roam is INSANE (All AI labs will steal it)](../raw/Pi%20Roam%20is%20INSANE%20%28All%20AI%20labs%20will%20steal%20it%29.md), video transcript, unnamed presenter, undated. Locator: "I can click here on share" (widget feedback from host and guest).
[^roam-comparison]: [Pi Roam is SO MUCH Better Than You Think! (vs T3, Orca)](../raw/Pi%20Roam%20is%20SO%20MUCH%20Better%20Than%20You%20Think%21%20%28vs%20T3%2C%20Orca%29.md), video transcript, unnamed presenter, undated. No timestamps, so locators are opening phrases: "you can extend the application itself" (voice mode); "I have here a mission control"; "go to the preferences" (appearance); "I already shared the link" (guest on the board).
[^roam-overview]: [Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant](../raw/Pi%20Roam%3A%20Every%20AI%20Lab%20Is%20Going%20To%20Copy%20This...%20It%27s%20Brilliant.md), video transcript, unnamed presenter, undated. No timestamps, so locators are opening phrases: "One thing that is also familiar" (Santa, disk cleanup, other plugins); "we can also have widgets"; "this microphone, this is also a plugin".
[^roam-teardown]: @chasen_liao, [Pi Roam architecture teardown](../raw/2135194320194179431/index.md), post on X, 2026-12-22, <https://x.com/chasen_liao/status/2135194320194179431>. Locators: "插件机制：Facet 与 Registry".
[^roam-handson]: @zujingpgg, [post on running Pi Roam](../raw/2135297519722615038/index.md), X, 2026-12-22, <https://x.com/zujingpgg/status/2135297519722615038>. Locators: "另一个亮点是生成式 UI" (iteration); "多人共享 Widget"; "单独分享 Widget"; [widget request](../raw/2135297519722615038/assets/HaIYPn3bYAARyV_.jpg); [shared view](../raw/2135297519722615038/assets/HaIYO-4agAAN3aa.jpg).
[^roam-breakdown]: @xiaomovps, [Pi Roam technical breakdown](../raw/2135538716898914393/index.md), Chinese post on X, 2026-12-23, <https://x.com/xiaomovps/status/2135538716898914393>. Locators: point 3.
[^roam-styles]: @xiaomovps, [how Armin and Mario use Pi Roam](../raw/2136693522631950753/index.md), Chinese post on X, 2026-12-26, <https://x.com/xiaomovps/status/2136693522631950753>. Locators: Armin and Mario paragraphs; [browser pane](../raw/2136693522631950753/assets/HacParBaYAAxIjX.jpg).
[^roam-design]: rcarmo/pi-roam-plugins, [Designing Pi Roam plugins](../raw/design/index.md), <https://rcarmo.github.io/pi-roam-plugins/design/>, undated. Locator: introduction and "Reusable components".
