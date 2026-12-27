---
type: Concept
title: Pi Roam
description: Earendil's public-alpha, self-hosted, multiplayer agent platform built from plugins on Pi Durable and Chord, with no shell sandbox yet.
tags: [ml, agents, coding-agents, pi]
status: stable
created: 2026-12-27
generated: { by: llm-wiki-agent/1, at: 2026-12-27T07:20:29Z }
stale_after: 2027-03-27
sources:
  - id: roam-announcement
    resource: ../raw/pi-roam/index.md
    scope: ../raw/pi-roam/
    kind: article
    title: Pi Goes Roaming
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
---

# Pi Roam

Pi Roam is Earendil's agent platform, announced as a public alpha on 2026-12-21. The vendor describes it as a small operating system for agents: it runs on a machine you control, is reached from a desktop app or a browser, supports several participants, and ships as a coding agent in which everything, including the coding app, is a plugin. It does not yet sandbox agents.[^roam-announcement]

Capabilities below are **reported**, and were not independently checked, unless labeled otherwise. The sources are the vendor's announcement, a narrated demo by a presenter named Armin, and three videos by unnamed presenters, one of which compares Roam with T3 Code.[^roam-announcement][^roam-demo][^roam-review][^roam-comparison][^roam-overview]

## Place in the Pi family

| Product | Role |
| --- | --- |
| Pi AI | Low-level TypeScript library for talking to inference providers |
| Pi Durable | Harness library for building agents that survive crashes |
| Pi CLI | Minimal, token-efficient terminal coding agent |
| Pi Roam | Agent platform built on Pi Durable and Chord |

Roam does not replace the Pi CLI. The two do not yet map cleanly onto each other, and Roam has no good terminal interface, though one is wanted later.[^roam-announcement]

## Design

- **Plugin-based core.** Roam is a small base made mostly of plugins. The built-in coding app is written against the internal Chord system. All plugins can be disabled to build something else.[^roam-announcement]
- **Self-extension.** The agent can write plugins from within a session, for example an issue tracker, a calendar, or a Kanban board that then orchestrates Roam. The stated intent is that data integrity and access controls hold while the layers above change.[^roam-announcement]
- **User control of data.** Conversations, documents, and credentials live on the user's machine. Agents work on machines the user picks, facilitated by Radius.[^roam-announcement]
- **Web first.** Roam uses open web protocols, and the desktop apps are thin wrappers around the same pages. It works on desktop and phone, every session and object has a permission-checked address, and Radius is optional because the whole system can be run independently.[^roam-announcement]
- **Harness on Pi Durable.** A session-info view lets you step through what the harness did: its tasks, the pieces that make up the prompt, and stored data such as the provider and token usage.[^roam-demo]
- **Lean identity prompt.** With a session-info plugin enabled, the comparison video shows the agent's identity prompt at 406 tokens. **Synthesis:** this is one part of the prompt, not the total context including tools and other pieces.[^roam-comparison]
- **Plugin reach.** Plugins can act in the UI, in the harness, or both, and are toggled in settings. They contribute "things", which can be almost anything, including MCP servers, prompt templates, and agent tools.[^roam-demo]
- **Code mode.** The agent has coding tools (read, write, edit, bash) and a code mode tool. With very few unnamed exceptions, tools are exposed only through code mode, including image generation built on Pi AI. Turning the code mode tool off removes code mode.[^roam-demo]
- **Model choice.** The demo switches between Opus and DeepSeek, the latter chosen for speed.[^roam-demo]
- **Open source.** The presenter calls Roam fully open source, built on Earendil's open libraries including Pi Durable, and runnable on your own infrastructure. Connecting an instance to Radius makes it reachable over the network from elsewhere.[^roam-demo]

See [Pi Roam Plugins and Widgets](pi-roam-plugins-and-widgets.md) for how the two extension forms differ and for a Kanban board that starts agent sessions.

## Workspace

The overview video shows these parts of the desktop app:[^roam-overview]

- **Sessions.** A chat can be started without a project, so no folder is attached to it. Sessions can be moved, archived, deleted, and shared.
- **Projects.** A project is scoped to a chosen folder.
- **Tools around the chat.** A file tree, terminals, and a session cost display.
- **Things and places.** The built-in tour describes a Pi as made of things, such as a model provider, a machine, instructions, and skills. Things live in places, and "global" is the first.

Servers, remote machines, roaming, and organizations are covered in [Pi Radius](pi-radius.md).

## Shared things and demonstrated uses

Objects can be placed in a session or at project level, where both people and the agent can operate them.[^roam-demo]

| Example | What the demo shows |
| --- | --- |
| Tic-tac-toe widget | Built on request in a side panel; two participants play, and either can ask the agent to take their turn |
| Drawing board | Multiplayer document that the agent can look at and draw on |
| Terminal view | The agent can read what is on screen |
| 3D printer plugin | Built with the coding tools; shows the printer, and the agent reads and switches its light |
| 3D models | Sliders reshape agent-built models; other participants see and move the same controls |
| Plant manager | Imported plant data with its own view; the agent reports and marks watering, and reads online plant databases |
| Build your Pi | A default onboarding plugin that appears once enabled |

The plant example shows Roam being used to manage persistent application data, not only agent chat.[^roam-demo]

## Multiplayer

People can be brought into one coding session or a whole project, and can mention people and things in conversations. Everyone watching a session sees the same live state, including applications being built, while keeping control of their own UI. Roles are fine-grained, and access rights and UIs can be tailored per user. Invitees can join from a link in a browser, even without an account.[^roam-announcement]

In the demo, the agent tells speakers apart. Radius accounts can make someone a permanent session member. The host can restrict the agent's control over their things and raise or lower other participants' rights.[^roam-demo]

The video adds these points:[^roam-review]

- **Guests use the host's model access.** A link guest in an incognito window, with no account or subscription of their own, worked in the session on the host's usage. The host can connect providers, including a ChatGPT or Claude subscription.
- **Where the server runs.** Starting Roam starts a server, local in the demo (the presenter's Mac). The presenter says it can also be remote or self-hosted, and guesses it can be hosted on Radius.
- **Shared controls.** While agents worked, changes the presenter made to their animation also appeared in the guest's view.

The presenter's motivation is that teammates who each run their own agents on their own copy of a project must keep syncing through GitHub, whereas Roam puts them in one live workspace.[^roam-review]

### Compared with T3 Code

The comparison video's presenter creates a guest link in both products. In T3 Code, the guest who joins can use the chat but does not have access to everything, and the presenter finds the experience clunky. In Roam, a guest reaches the things the host built locally and can work on them. The presenter judges Roam's multiplayer the better integrated of the two. This is one brief demo with unstated versions and permission settings.[^roam-comparison]

### Several models in one session

Asked to use Opus as another agent, the session's agent started it as a sub-agent, and the two models worked on the same canvas while a guest watched. The presenter found that an older Opus version had been picked than the one he wanted, and asked for a change. The result was an animation that he himself called weird.[^roam-review]

The presenter also says other AI agents can join the server. **Synthesis:** the video shows only a sub-agent inside Roam, not an external tool such as Claude Code or Codex connecting to it.[^roam-review]

The overview video shows a self-made "night shift" plugin in which three agents, running on a MacBook and a Mac Mini and using GPT and Gemini models, compose music in one shared session. They write parts of a common score in real time and message each other to coordinate.[^roam-overview]

## Limits at announcement

- **No sandboxing.** Agents have full access to the machines they work on, like the CLI's "yolo mode". Roles govern what agents can do with things in Roam, **not what they can do in a shell**. Sandboxing is promised.[^roam-announcement] The demo's claim of "access controls of everything" is made about Roam things and participants, and does not mention the shell or sandboxing.[^roam-demo]
- **Platforms.** The Windows build is experimental and behind the Mac app. Linux has no desktop app and uses the web app.[^roam-announcement]
- **Not yet shipped.** Backup storage and task scheduling are planned, alongside sandboxing.[^roam-announcement] The presenter also calls the product early, with much still missing.[^roam-demo]

**Synthesis (security):** because roles do not restrict the shell, inviting someone who can prompt an agent may give them indirect use of that machine with the agent's full access. Treat invitations as machine-level trust until sandboxing exists. Likewise, "your data under your control" describes where data is stored; the announcement does not say what is sent to hosted inference providers.[^roam-announcement] A link guest's requests also consume the host's model usage; no source mentions a spending limit per guest.[^roam-review]

The comparison video's presenter also finds Roam's UI still clunky and not very intuitive.[^roam-comparison]

The overview video's presenter judges the app aimed at enterprises and very technical users, because it surfaces details such as agent tools, `AGENTS.md`, MCP JSON, prompt templates, and skills that casual "vibe coders" would not want. He also finds the folder picker for new projects unintuitive.[^roam-overview]

## Interface example

**Observed** in the announcement's screenshot: a sidebar of sessions grouped in folders, a central chat, and a right-hand panel holding a 3D-printing plugin with a model view, a source tab, and parameter sliders. The footer shows the model, effort level, and session cost. The panel's values (1 mm backing plate, 5 mm total) differ from the agent's preceding message (2 mm plate, 6 mm total); the source does not explain why.[^roam-announcement]

## Coverage and limits

- **Announcement.** The text and its one AVIF screenshot were inspected; the screenshot was viewed as a single still frame. Email-style header chrome and contact addresses were excluded as boilerplate. The upstream page was not re-fetched.
- **Demo transcript.** The full text was read. It has no date, URL, or timestamps, and the video was not available, so on-screen results are known only from the narration.
- **Transcription (synthesis).** Speech-to-text garbles names. "PyRome" is read as Pi Roam, "Arendal" as Earendil, "PyDurable", "Pyne", and "PyDroid" as Pi Durable, and "court plugin and application framework" as probably Chord. Phrases that could not be resolved were left out.

- **Review video transcript.** The full text was read. It has no date, URL, presenter name, or timestamps, and the video was not available. "PyRome" and "Pyrom" are read as Pi Roam and "Reus" or "radios" as Radius (**synthesis**). The second model's name, heard as "Astra", and the Opus version numbers are unconfirmed. The shared controls are read as belonging to the animation, not Roam's own UI. Claims that Roam is the first real multiplayer agent app, and that other AI labs will copy it within months, are opinion and were left out.

- **Comparison video transcript.** The full text was read. It has no date, URL, presenter name, or timestamps, and the video was not available. It is unknown whether its presenter also made the review video. "PyRoam", "Pyrom", and "Pyperome" are read as Pi Roam, "PyGPT" and "pie agent" as Pi, and "T3 chat" as T3 Code (**synthesis**). Despite its title, it says nothing specific about Orca. Predictions that competitors will copy Roam, general claims about other harnesses, and an unidentified Anthropic article on simpler instructions were left out.

- **Overview video transcript.** The full text was read. It has no date, URL, presenter name, or timestamps, and the video was not available. "PyRome" and "Pyrom" are read as Pi Roam and "Pie" or "Py" as Pi (**synthesis**). Model version names are unconfirmed. Its opening suggestion to think of Roam as a desktop wrapper for the Pi CLI is a teaching simplification and was not recorded as design. Predictions that AI labs will copy the features were left out.

No code was inspected or run. No source gives a Roam version number, license name, or pricing. The announcement and Armin's demo are treated as vendor material, and all five sources are promotional in tone.

[^roam-announcement]: Earendil, [Pi Goes Roaming](../raw/pi-roam/index.md), 2026-12-21, <https://earendil.com/posts/pi-roam/>. Locators: introduction (definition, plugins); "The Pi Family"; "Why Roam Exists" (data control, multiplayer); "Pi Roam Builds Itself" (plugins, Chord); "Why the Web"; "Available as an Alpha" (limits); interface example: [screenshot](../raw/pi-roam/assets/pi-roam-demo-2x.avif), chat pane and right panel.
[^roam-demo]: Armin, [Meet Pi Roam](../raw/Meet%20Pi%20Roam.md), demo transcript, undated. No timestamps, so locators are opening phrases: "go here into session info" (Pi Durable); "build me a little tic-tac-toe game" (widget, invites, Radius accounts); "this is all based on plugins" (plugins, things, code mode, image generation); "my 3D printer" (printer, models); "a project here called Plants" (plant data); "I want to add a board" (board); "you have access controls" (rights); "the last thing I want to say" (open source, Radius).
[^roam-review]: [Pi Roam is INSANE (All AI labs will steal it)](../raw/Pi%20Roam%20is%20INSANE%20%28All%20AI%20labs%20will%20steal%20it%29.md), video transcript, unnamed presenter, undated. No timestamps, so locators are opening phrases: "first, let's open the actual app" (providers); "I can click here on share" (link guest, usage); "the problem that I also have" (GitHub); "What actually happened here" (server, other agents); "I have here a project" (sub-agent); "the cool thing is that if I go here" (shared controls).
[^roam-comparison]: [Pi Roam is SO MUCH Better Than You Think! (vs T3, Orca)](../raw/Pi%20Roam%20is%20SO%20MUCH%20Better%20Than%20You%20Think%21%20%28vs%20T3%2C%20Orca%29.md), video transcript, unnamed presenter, undated. No timestamps, so locators are opening phrases: "the killer feature of PyRome" (guest link); "If we take a comparison" (T3 Code); "go to plugins" (session info, 406 tokens); "I don't think everything is perfect" (UI).
[^roam-overview]: [Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant](../raw/Pi%20Roam%3A%20Every%20AI%20Lab%20Is%20Going%20To%20Copy%20This...%20It%27s%20Brilliant.md), video transcript, unnamed presenter, undated. No timestamps, so locators are opening phrases: "let's start with the mindset" (sessions); "We also have a files tree"; "let me show you how to create a new project"; "multiplayer, multiple coding agents composing music" (night shift); "they are surfacing quite a lot of technical details" (audience); "Show me around" (things and places).
