---
type: Concept
title: Pi Roam Agent Orchestration
description: Two ways Pi developers are reported to run many agents in Pi Roam, a self-made Kanban app versus ad hoc flows with self-updating progress widgets.
tags: [ml, agents, coding-agents, pi]
status: stable
created: 2026-12-27
generated: { by: llm-wiki-agent/1, at: 2026-12-27T07:35:00Z }
stale_after: 2027-03-27
sources:
  - id: roam-styles
    resource: ../raw/2136693522631950753/index.md
    scope: ../raw/2136693522631950753/
    kind: social-post
    title: "Post by @xiaomovps on X: how Armin and Mario use Pi Roam"
---

# Pi Roam Agent Orchestration

[Pi Roam](pi-roam.md) does not appear to impose one way of running several agents. A post on X contrasts two Pi core developers: Armin built a Kanban app to manage a team of agents, while Mario builds each flow on the spot and says he needs no fixed workflow. The post and the two posts it screenshots are **reported**. What the screenshots show is **observed**, but none of the behavior was checked.[^roam-styles]

## Two styles

| | Armin: Kanbanestrator | Mario: ad hoc flows |
| --- | --- | --- |
| Structure | A self-made "Jira for agents" board | Built as needed, then left to run |
| Human role | Product manager of an agent team | Talks to the session's agent, which runs sub-agents |
| Progress | On the board | Small trackers that sub-agents update while working |
| Availability | Personal demo, no public repository | No packaged workflow described |

Armin's post frames the app ironically: since everyone knows Roam's UX is a disaster, the obvious fix is to build a Jira for agents. **Synthesis:** read this as a joke, not as a measured usability finding. His screenshot shows Kanbanestrator as an app on the start screen, beside "Coding", "Mail & Calendar", and "Show me around". The attached 5:03 video was not captured, so how the board works is unknown.[^roam-styles]

Mario's post says he has used Roam this way for months, and before that used its predecessor, p2.[^roam-styles]

An earlier, separate demo of a board that starts agent sessions is described in [Pi Roam Plugins and Widgets](pi-roam-plugins-and-widgets.md). No source says it is related to Kanbanestrator.[^roam-styles]

## A self-updating progress widget

**Observed** in the screenshot of Mario's post: a session titled "Claude Projects as a Pi Roam app" has four sub-agents running and a widget called "In flight" beside the chat. The agent describes it like this:[^roam-styles]

- One card per job (four jobs; three are visible), with the current step, a progress bar, and remaining steps.
- Each builder writes its own card when a step starts or finishes, when something goes wrong, and at least every 20 minutes or so. Changes show live.
- A "Needs you" area appears at the top when something waits for the user.
- A card silent for 30 minutes is flagged "no word for a while", which may only mean a long build.
- After the first version, "done" means the builder checked its own work. The agent says it will still check important results itself before calling something finished.

**Synthesis:** this is a reusable pattern for delegated work: agents report into a shared view, silence is made visible, and self-reported completion is kept separate from verified completion.[^roam-styles]

The visible cards cover a coordinator app, a browser plugin fix, and a Mac computer-use plugin. The coordinator card lists its remaining steps as a first version in a second Pi, Pi driving it in a browser pane, and then the user's real Pi with the user's OK. A browser pane in the same window shows another Roam instance on a local address, marked as shared between the user and Pi, with a "Pause Pi" control. **Synthesis:** changes to Roam can be tried on a second instance before they reach the one in daily use.[^roam-styles]

The session footer shows Claude Opus 5.6 at high effort and a session cost above US$50. **Synthesis:** running several builders in parallel can be expensive; one screenshot gives no rate or breakdown.[^roam-styles]

## Where the work runs

The post says Mario's tasks run on Hetzner and his laptop, and that he can pick them up from his phone at any time. It also says he grumbled that porting Claude Projects was rather unnecessary. Neither statement appears in the screenshot, apart from the session title.[^roam-styles] See [Pi Roam Self-Hosting](pi-roam-self-hosting.md).

## Relationships

- Part of: [Pi Roam](pi-roam.md)
- Uses: [Pi Roam Plugins and Widgets](pi-roam-plugins-and-widgets.md)

## Coverage and limits

The Chinese post and both screenshots were inspected. Neither the upstream page, the linked broadcast, nor Armin's video was opened. The two developers' posts are screenshots of X's Chinese machine translation of English originals, so their wording here is a back-translation (**synthesis**). The fourth job card is off screen. Pi Roam's limit of no shell sandbox applies to these agents too; see [Pi Roam](pi-roam.md).[^roam-styles]

[^roam-styles]: @xiaomovps, [how Armin and Mario use Pi Roam](../raw/2136693522631950753/index.md), Chinese post on X, 2026-12-26, <https://x.com/xiaomovps/status/2136693522631950753>. Locators: opening paragraphs (two styles, Hetzner); [Armin's post and start screen](../raw/2136693522631950753/assets/HacParEb0AAn6E4.jpg); [Mario's post, widget, and browser pane](../raw/2136693522631950753/assets/HacParBaYAAxIjX.jpg).
