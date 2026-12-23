---
type: Concept
title: Building and reusing a design system in Claude Design
description: How to create, refine and reuse a Claude Design system so pages and projects keep one visual identity.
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
  - id: ben-19-claude-design-tips
    resource: ../raw/19-tips-to-level-up-your-claude-designs-in-17-min.md
    kind: transcript
    title: 19 tips to level up your Claude designs in 17 min
  - id: shopify-claude-design
    resource: ../raw/how-to-use-claude-design-like-a-pro.md
    kind: transcript
    title: How to use Claude Design like a pro
  - id: jamie-beginners-guide
    resource: "../raw/the-new-claude-design---complete-beginner%27s-guide.md"
    kind: transcript
    title: "The new Claude Design: complete beginner's guide"
---

Build the visual rules once (color, type, spacing, components), then prompt later screens with content and structure only. The aim is to stop drift, where each new page invents new buttons or fonts. This is one video's reported demonstration, not tested here.[^ds-claude-code-video]

## Create

- Claude Design guides you through a design system during setup; the speaker says not to skip it.[^ds-claude-code-video]
- Sources can be a plain-language brand description, an existing codebase, screenshots, a live website or brand files.[^ds-claude-code-video]
- From a description, give product, audience, tone and visual direction. Exact hex codes and font names are not needed.[^ds-claude-code-video]

Example prompt:[^ds-claude-code-video]

> A design system for a modern, trustworthy small business finance app. Clean and calm, generous spacing, a confident primary color, and clear, readable typography. Give me a color palette, a typographic scale, spacing tokens, and a core component set, buttons, cards, form fields, and navigation.

The reported output is a palette (primary, secondary, accent, neutrals), a type scale, spacing tokens (gaps, margins, padding) and components (buttons with states, cards, form fields, navigation).[^ds-claude-code-video]

Another video gives the setup path and inputs:[^shopify-claude-design]

- On the Claude Design home page, open the design system drop-down and choose to create one.[^shopify-claude-design]
- Give a name and an elevator-pitch blurb: what you sell, for whom, and the intended feel.[^shopify-claude-design]
- Upload what exists: logo, fonts, brand assets, notes, writing samples or inspiration. With no assets, describe the look under other notes (for example a minimalist beach theme with block fonts). Claude chat can help pick colors and fonts first.[^shopify-claude-design]
- Answer the clarifying questions asked during generation. The result is a brand kit with palette, typography and reusable assets such as buttons and cards.[^shopify-claude-design]

The speaker treats an unfinished design system as the first cause of generic output.[^shopify-claude-design]

A third video adds detail on setup:[^jamie-beginners-guide]

- "Create design system" offers creating it in Claude Design (connect Figma or GitHub, or upload slides and assets) or with Claude Code, meant for developers with existing components. Ready-made systems (Modernist, Classical, Nocturne) are included for a quick style.[^jamie-beginners-guide]
- The form takes a company name, a one-line blurb, examples, fonts, logos and assets, and notes. All examples are optional. The speaker cites Anthropic guidance that real examples beat specs: a finished on-brand design says more than a palette.[^jamie-beginners-guide]
- From one logo, two images and a note, the demo output a readme with brand story and tone rules, fonts and hex codes read from a brand card, an editable label and logo badge, a color scale, core components and a mock homepage.[^jamie-beginners-guide]
- It flagged a substituted icon set and asked to confirm a product list found in an asset.[^jamie-beginners-guide]

## Refine

- Verify what was extracted: everything uploaded becomes brand truth, including forgotten or outdated items. In the demo two discontinued products were picked up and had to be removed; each card has a feedback/edit control, and a later website build honored the correction.[^jamie-beginners-guide]
- Before building screens, review the whole system for anything that looks off-brand; it is cheapest to fix then.[^ds-claude-code-video]
- Change only the affected token and say what to keep, for example: "Keep everything else the same, make the primary color one shade lighter, only change the heading font to something more geometric."[^ds-claude-code-video]
- On a screen, comment on one element ("Give this card a bit more internal padding, only this card"), move or resize it by hand, or use sliders for settings such as spacing.[^ds-claude-code-video]

## Reuse

- Page prompts name only content and structure. The demo built home, about and pricing pages without repeating any styling.[^ds-claude-code-video]
- For a new project: "Start a new project using our existing design system. Do not create a new system, just apply the one that we already built."[^ds-claude-code-video]
- Small per-element fixes may still be needed.[^ds-claude-code-video]

The video states Claude Design is included in Claude Pro, Max, Team and Enterprise at no extra cost (reported, time-sensitive).[^ds-claude-code-video]

## Contradictions

Whether components belong in one reusable system:

- This video puts a core component set in the system and reuses it on a different product.[^ds-claude-code-video]
- The Shopify video also describes the generated system as including reusable buttons and cards.[^shopify-claude-design]
- Jamie's demo system also builds buttons, forms and product cards.[^jamie-beginners-guide]
- Ben says a design system covers brand guidelines only, while layout, structure, components and feel differ by use case; with several use cases, keep separate systems or per-use-case style guides.[^ben-19-claude-design-tips]

## Relationships

- Detail of: [Steering Claude toward distinctive designs](claude-design-direction.md).
- Followed by: [Handing Claude Design work to Claude Code](claude-design-code-handoff.md).
- Related: [Iterating on and reviewing Claude designs](claude-design-iteration.md), for targeted feedback.

[^ds-claude-code-video]: [How to build a design system using Claude Code + Claude Design](../raw/how-to-build-a-design-system-using-claude-code-%252b-claude-design.md), video transcript; creator, URL and date not captured. No headings or timestamps; locator is the passages on the workspace, system creation, page building and the second project. On-screen results are not in the transcript, and the speaker promotes their own masterclass. "Cloud" in the transcript is read as "Claude".
[^ben-19-claude-design-tips]: [19 tips to level up your Claude designs](../raw/19-tips-to-level-up-your-claude-designs-in-17-min.md), video transcript; tips 2 and 19, counted in spoken order.
[^shopify-claude-design]: [How to use Claude Design like a pro](../raw/how-to-use-claude-design-like-a-pro.md), Learn With Shopify video transcript, presenter transcribed as Margaret Lefton; URL and date not captured. No headings or timestamps; locator is the design system chapter and the first mistake in chapter 8. On-screen results are not in the transcript, and the video promotes Shopify.
[^jamie-beginners-guide]: [The new Claude Design: complete beginner's guide](../raw/the-new-claude-design---complete-beginner%2527s-guide.md), video transcript; presenter gives the name Jamie; URL and date not captured, title taken from the filename. Locator: lines 62-103 of the raw file. On-screen results are not in the transcript. "Claw" is read as "Claude".
