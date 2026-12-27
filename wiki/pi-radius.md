---
type: Concept
title: Pi Radius
description: Earendil's optional cloud service for Pi Roam that relays a self-run server to the internet, offers hosted models, and manages organizations.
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
  - id: roam-overview
    resource: "../raw/Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant.md"
    kind: transcript
    title: "Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant (video transcript)"
---

# Pi Radius

Radius is Earendil's cloud service around [Pi Roam](pi-roam.md). It makes a Roam server you run reachable from elsewhere, offers hosted model inference, and provides accounts and organizations. The vendor says it is optional, since the whole system can be run independently.[^roam-announcement] Claims here are **reported** and were not independently checked.[^roam-overview]

## What it provides

- **Relay.** The desktop app starts a server on the host's computer, which is not otherwise reachable from outside. Once the host logs in to Radius, share links are exposed to the internet through it. The presenter says that without Radius one would need something like Tailscale.[^roam-overview] Connecting an instance to Radius is also how the demo describes reaching it over the network.[^roam-demo]
- **Inference.** The presenter's account shows 43 hosted models, including ones from Anthropic, OpenAI, Mistral, MiniMax, and GLM. They appear in Roam's model picker, next to providers the user connects directly. The presenter compares this part to OpenRouter and guesses it is part of the business model.[^roam-overview]
- **Accounts.** A Radius account can make someone a permanent session member.[^roam-demo] A link guest can sign in with Radius or continue without an account.[^roam-overview]
- **Organizations.** The web dashboard shows the organization's budget and tokens spent. Managers can invite members, who then get access to the organization's servers, and can configure policy, people, groups, invite links, access, and agents.[^roam-overview]

## Terms

| Term | Meaning |
| --- | --- |
| Server | A running Roam instance with its own workspace |
| Machine | A computer that agents work on; a server can have remote machines added |
| Roaming | Reaching your server from elsewhere, for example from a phone |
| Multiplayer | What people do together once they are in the chat |

Adding a remote machine is not the same as connecting to another server. With two servers (a MacBook Pro and a Mac Mini), choosing the other one in a dropdown replaced the whole sidebar and workspace instead of merging the two. The Mac Mini was also set up as a remote machine. The presenter says you can ask the agent to guide either connection.[^roam-overview]

A server can run in the desktop app or on an always-on machine, and be used from a browser on a laptop or phone.[^roam-overview]

## Access and privacy

Threads are private by default, which the presenter likens to a private Slack channel, because the server may be used by everyone in the organization who has access to it.[^roam-overview]

**Synthesis (security):** organization membership grants access to servers, and Roam's roles do not restrict what an agent can do in a shell (see [Pi Roam](pi-roam.md)). Private threads limit who sees a conversation; nothing here shows that they isolate the underlying machine.[^roam-announcement][^roam-overview]

## Usability

The presenter finds the roles, permissions, and policies well suited to enterprises but over-engineered and confusing for playing around with friends, and wishes they were hidden for casual users.[^roam-overview]

## Relationships

- Part of: [Pi Roam](pi-roam.md)

## Coverage and limits

No source gives Radius pricing, a technical description of the relay, or what data passes through or is kept by Radius.

The overview video transcript has no date, URL, presenter name, or timestamps, and the video was not available. "PyRome" is read as Pi Roam, and "Replicate", "Reus", and "radios" as Radius (**synthesis**). One model name, heard as "Chemikate 3", is unresolved and was left out.[^roam-overview]

[^roam-announcement]: Earendil, [Pi Goes Roaming](../raw/pi-roam/index.md), 2026-12-21, <https://earendil.com/posts/pi-roam/>. Locators: "Why the Web" (Radius optional); "Available as an Alpha" (no sandbox).
[^roam-demo]: Armin, [Meet Pi Roam](../raw/Meet%20Pi%20Roam.md), demo transcript, undated. Locators are opening phrases: "build me a little tic-tac-toe game" (Radius accounts); "the last thing I want to say" (network access).
[^roam-overview]: [Pi Roam: Every AI Lab Is Going To Copy This... It's Brilliant](../raw/Pi%20Roam%3A%20Every%20AI%20Lab%20Is%20Going%20To%20Copy%20This...%20It%27s%20Brilliant.md), video transcript, unnamed presenter, undated. No timestamps, so locators are opening phrases: "you can also add different remote machines"; "You can run Pyrom as a desktop application or a server" (server, links); "The way that this is achieved" (relay); "Replicate is also an inference server" (models); "Every thread here is private" (privacy, servers); "I have my homepage for Radios" (organizations); "the way that it works out of the box" and "I just hope that they can better nail the UX" (usability).
