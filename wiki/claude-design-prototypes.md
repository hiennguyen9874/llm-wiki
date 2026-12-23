---
type: Concept
title: Building clickable prototypes in Claude Design
description: How to turn a static Claude Design page into a clickable prototype and test it before changing the live site.
tags: [design, claude, workflow]
status: stable
created: 2026-12-23
generated: { by: llm-wiki-agent/1, at: 2026-12-23T16:06:08Z }
stale_after: 2027-06-21
sources:
  - id: shopify-claude-design
    resource: ../raw/how-to-use-claude-design-like-a-pro.md
    kind: transcript
    title: How to use Claude Design like a pro
  - id: jamie-beginners-guide
    resource: "../raw/the-new-claude-design---complete-beginner%27s-guide.md"
    kind: transcript
    title: "The new Claude Design: complete beginner's guide"
---

A static Claude Design page can be turned into a clickable prototype by asking for one, then shown to users before the real site changes. These are two videos' reported workflows, not tested here.[^shopify-claude-design][^jamie-beginners-guide]

## Workflow

- In the design chat, prompt "create a working prototype". Buttons are reported to click through, an add-to-cart button to show its state change, and pages to connect to each other.[^shopify-claude-design]
- Put a new checkout or page layout in front of a real person and watch them use it.[^shopify-claude-design]
- Iterate on one element, such as the add-to-cart button; navigation, product pages and checkout are reported to stay unchanged.[^shopify-claude-design]

## From the UI mockup template

- Pick the template and design system, list the pages, and choose interactive prototype (working navigation) or static mockups when asked. The demo had home, shop, coffee and about pages with add-to-cart.[^jamie-beginners-guide]
- Asking for two or three home hero options produced an on-canvas switcher.[^jamie-beginners-guide]
- Image positions are drop zones; you supply the photos.[^jamie-beginners-guide]
- It remains a mockup: no one can visit it and there is no real checkout. Use it to test an idea, show a client or hand off. Design is for iterating on looks, Claude Code for building the real thing.[^jamie-beginners-guide]

Neither source shows any real back end, payment or data connection; see [code handoff](claude-design-code-handoff.md) for adding working behavior.

## Relationships

- Follows: [Designing landing pages with Claude](claude-landing-page-design.md).
- Refined by: [Iterating on and reviewing Claude designs](claude-design-iteration.md).

[^shopify-claude-design]: [How to use Claude Design like a pro](../raw/how-to-use-claude-design-like-a-pro.md), Learn With Shopify video transcript, presenter transcribed as Margaret Lefton; URL and date not captured. No headings or timestamps; locator is chapter 5 (interactive prototype). On-screen results are not in the transcript, and the video promotes Shopify.
[^jamie-beginners-guide]: [The new Claude Design: complete beginner's guide](../raw/the-new-claude-design---complete-beginner%2527s-guide.md), video transcript; presenter gives the name Jamie; URL and date not captured, title taken from the filename. Locator: lines 95-122 of the raw file. On-screen results are not in the transcript. "Claw" is read as "Claude".
