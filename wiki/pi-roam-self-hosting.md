---
type: Concept
title: Pi Roam Self-Hosting
description: Where to run a Pi Roam server and how to reach it, including a user's headless Ubuntu setup over Tailscale with the web app installed as a PWA.
tags: [ml, agents, coding-agents, pi]
status: stable
created: 2026-12-27
generated: { by: llm-wiki-agent/1, at: 2026-12-27T07:35:00Z }
stale_after: 2027-03-27
sources:
  - id: roam-handson
    resource: ../raw/2135297519722615038/index.md
    scope: ../raw/2135297519722615038/
    kind: social-post
    title: "Post by @zujingpgg on X: running Pi Roam on a headless Ubuntu server"
  - id: roam-announcement
    resource: ../raw/pi-roam/index.md
    scope: ../raw/pi-roam/
    kind: article
    title: Pi Goes Roaming
  - id: roam-overview
    resource: "../raw/Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant.md"
    kind: transcript
    title: "Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant (video transcript)"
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
---

# Pi Roam Self-Hosting

A [Pi Roam](pi-roam.md) server can run inside the desktop app or on an always-on machine and be used from a browser. One user reports running it on an Ubuntu server with no desktop environment, reaching it from other devices over a Tailscale private network, and installing the web page in Chrome as a PWA (Progressive Web App). This is **reported** and was not reproduced.[^roam-handson][^roam-overview]

## Where to run it

| Setup | Notes |
| --- | --- |
| Desktop app | The app starts a server on your computer.[^roam-overview] Linux has no desktop app and uses the web app.[^roam-announcement] |
| Always-on machine | Used from a browser on a laptop or phone.[^roam-overview] |
| Headless Ubuntu server | The service stays running and other devices connect to it.[^roam-handson] |

A post says Mario Zechner's tasks run on Hetzner and his laptop, with a phone used to take over at any time. **Observed** in its screenshot: Roam is open in a desktop browser at an address on a personal domain. The post does not say which machine hosts the server or how the phone and browser reach it.[^roam-styles]

## How to reach it

- **[Pi Radius](pi-radius.md).** Earendil's optional relay makes a server you run reachable from outside.[^roam-overview][^roam-announcement]
- **Private network.** A video presenter says that without Radius one needs something like Tailscale.[^roam-overview] The Ubuntu user did that: server on Ubuntu, other devices over Tailscale.[^roam-handson]

- **Your own reverse proxy.** One post says self-hosting is free and that a reverse proxy of your own also gives access from the public internet. It gives no configuration.[^roam-breakdown]

**Synthesis:** with a private network only, anyone you share a link with also has to be able to reach that network.[^roam-handson]

## Install as a web app

Chrome offers to install the page as an app in its own window. **Observed** in the post's screenshots: an install icon in the address bar and an "Install app" dialog for Pi Roam, at an address that begins `roam.` and is otherwise blurred.[^roam-handson]

The post does not say how that address or HTTPS was set up. **Synthesis**, from general browser behavior rather than the source: Chrome normally needs HTTPS to install a remote site, so plan for it.[^roam-handson]

## First run

**Observed** in a screenshot of the start screen: it offers "Coding" and "Show me around", and asks for a model provider. The choices shown are Radius (inference, roaming, multiplayer), OpenRouter, Anthropic, OpenAI, GitHub Copilot, Google, and "All model providers", which also accepts a compatible endpoint.[^roam-handson]

## Security

Roam does not yet sandbox agents.[^roam-announcement] One post says the vendor advises a virtual machine, Docker, or a spare computer; this was not confirmed in vendor material.[^roam-breakdown] **Synthesis:** before exposing a server publicly through a reverse proxy, take that isolation seriously.[^roam-breakdown] **Synthesis:** a private network limits who can reach the server, not what an agent can do on it. Run it on a machine whose whole contents you are willing to expose to everyone who can prompt the agent.[^roam-announcement][^roam-handson]

## Relationships

- Part of: [Pi Roam](pi-roam.md)
- Uses: [Pi Radius](pi-radius.md) (optional)
- Process layout: [Pi Roam Runtime Architecture](pi-roam-runtime-architecture.md)

## Coverage and limits

No source used here gives install commands, system requirements, how to keep the service running, or the Tailscale configuration. The post's text and five screenshots were inspected; its upstream page was not re-fetched.[^roam-handson]

[^roam-handson]: @zujingpgg, [post on running Pi Roam](../raw/2135297519722615038/index.md), X, 2026-12-22, <https://x.com/zujingpgg/status/2135297519722615038>. Locators: opening paragraph (Ubuntu server); "既然服务和界面能分开跑" (Tailscale, PWA); [start screen](../raw/2135297519722615038/assets/HaIYStaasAAD_hX.jpg); [install dialog](../raw/2135297519722615038/assets/HaIYTVDb0AALNMx.jpg).
[^roam-announcement]: Earendil, [Pi Goes Roaming](../raw/pi-roam/index.md), 2026-12-21, <https://earendil.com/posts/pi-roam/>. Locators: "Why the Web" (Radius optional); "Available as an Alpha" (no sandbox, Linux).
[^roam-overview]: [Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant](../raw/Pi%20Roam%3A%20Every%20AI%20Lab%20Is%20Going%20To%20Copy%20This...%20It%27s%20Brilliant.md), video transcript, unnamed presenter, undated. Locators are opening phrases: "You can run Pyrom as a desktop application or a server"; "The way that this is achieved" (relay, Tailscale).
[^roam-breakdown]: @xiaomovps, [Pi Roam technical breakdown](../raw/2135538716898914393/index.md), Chinese post on X, 2026-12-23, <https://x.com/xiaomovps/status/2135538716898914393>. Locators: point 4 (hosting, access) and the sandbox warning after it.
[^roam-styles]: @xiaomovps, [how Armin and Mario use Pi Roam](../raw/2136693522631950753/index.md), Chinese post on X, 2026-12-26, <https://x.com/xiaomovps/status/2136693522631950753>. Locators: paragraph on Hetzner and the laptop; [browser address bar](../raw/2136693522631950753/assets/HacParBaYAAxIjX.jpg).
