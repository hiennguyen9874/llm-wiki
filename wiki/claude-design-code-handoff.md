---
type: Concept
title: Handing Claude Design work to Claude Code
description: How to move Claude Design screens into code, add behavior without restyling, and sync code changes back.
tags: [design, claude, workflow]
status: stable
created: 2026-12-23
generated: { by: llm-wiki-agent/1, at: 2026-12-23T16:06:08Z }
stale_after: 2027-06-21
sources:
  - id: ds-claude-code-video
    resource: "../raw/how-to-build-a-design-system-using-claude-code-%2b-claude-design.md"
    kind: transcript
    title: How to build a design system using Claude Code + Claude Design
  - id: shopify-claude-design
    resource: ../raw/how-to-use-claude-design-like-a-pro.md
    kind: transcript
    title: How to use Claude Design like a pro
  - id: jamie-beginners-guide
    resource: "../raw/the-new-claude-design---complete-beginner%27s-guide.md"
    kind: transcript
    title: "The new Claude Design: complete beginner's guide"
---

Claude Design supplies a consistent front end; Claude Code turns it into a working product. Export with the handoff to Claude Code, add behavior while locking styles to the design system, and optionally push code changes back with Design Sync. All of this is one video's reported demonstration, not tested here.[^ds-claude-code-video]

## Handoff

1. In Claude Design, open the export menu and choose the handoff to Claude Code.[^ds-claude-code-video]
2. The bundle is said to carry design files, design tokens, component structure and each screen's purpose, not just images.[^ds-claude-code-video]
3. In Claude Code, check that components are still reusable components and tokens have not become hardcoded values.[^ds-claude-code-video]
4. Run the project and compare it with the canvas.[^ds-claude-code-video]

A second video also recommends handing off to Claude Code so developers build from the design rather than from a screenshot.[^shopify-claude-design]

A third video says the share menu can send the whole project to Claude Code to build a real site with a database and payments (not demonstrated).[^jamie-beginners-guide]

## Add behavior

The handoff does not provide routing, back-end logic or real data connections.[^ds-claude-code-video] Instruct Claude Code not to introduce new colors, buttons, spacing or component styles.[^ds-claude-code-video]

- "Wire up navigation across the site. The navbar should link to each page, all routes should load correctly, and clicking any link should take me to the right page."[^ds-claude-code-video]
- "Connect the interactive elements, make the contact form actually submit, and make the pricing buttons trigger their intended action. Keep every component styling exactly as it is from the design system."[^ds-claude-code-video]

Then click through every route and compare updated components with the originals. User accounts, a database and more complex back-end logic are extra work outside the demo. The transcript does not say where form submissions go.[^ds-claude-code-video]

## Sync back

Ask Claude Code to make the change and push it to Claude Design with Design Sync (the demo changes the primary button color). This is meant to stop code and canvas drifting apart. Design Sync is described as beta, so verify its behavior in your setup.[^ds-claude-code-video]

## Relationships

- Depends on: [Building and reusing a design system in Claude Design](claude-design-system.md).
- Related: [Exporting and sharing Claude Design work](claude-design-deliverables.md), for other outputs.

[^ds-claude-code-video]: [How to build a design system using Claude Code + Claude Design](../raw/how-to-build-a-design-system-using-claude-code-%252b-claude-design.md), video transcript; creator, URL and date not captured. No headings or timestamps; locator is the passages on the export handoff, navigation, interactive elements and Design Sync. On-screen results are not in the transcript, and the speaker promotes their own masterclass. "Cloud" in the transcript is read as "Claude".
[^shopify-claude-design]: [How to use Claude Design like a pro](../raw/how-to-use-claude-design-like-a-pro.md), Learn With Shopify video transcript, presenter transcribed as Margaret Lefton; URL and date not captured. No headings or timestamps; locator is chapter 7 (export and share). On-screen results are not in the transcript, and the video promotes Shopify.
[^jamie-beginners-guide]: [The new Claude Design: complete beginner's guide](../raw/the-new-claude-design---complete-beginner%2527s-guide.md), video transcript; presenter gives the name Jamie; URL and date not captured, title taken from the filename. Locator: lines 170-173 of the raw file. On-screen results are not in the transcript. "Claw" is read as "Claude".
