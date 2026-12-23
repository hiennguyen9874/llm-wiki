---
type: Concept
title: Steering Claude toward distinctive designs
description: How to give Claude design direction so output is consistent and avoids its generic default look.
tags: [design, claude]
status: stable
created: 2026-12-23
generated: { by: llm-wiki-agent/1, at: 2026-12-23T16:04:17Z }
sources:
  - id: ben-19-claude-design-tips
    resource: ../raw/19-tips-to-level-up-your-claude-designs-in-17-min.md
    kind: transcript
    title: 19 tips to level up your Claude designs in 17 min
  - id: ben-claude-design-2
    resource: "../raw/claude-design-2.0-is-unbelievably-good-(master-it-in-17-min).md"
    kind: transcript
    title: Claude Design 2.0 is unbelievably good (master it in 17 min)
---

Claude's design quality depends on the direction it gets: exclude its default style, supply a design system and concrete references, and use precise style vocabulary. These are one practitioner's (Ben's) reported recommendations across two videos, with no controlled comparison; agreement between them is not independent corroboration.[^ben-19-claude-design-tips][^ben-claude-design-2]

## Ban the default look (tip 1)

The speaker describes Claude's default as a cream background, a serif headline with one italic word, an orange-brown accent and small all-caps labels that are hard to read. He advises telling Claude never to use it. Avoiding it does not by itself give consistent quality.[^ben-19-claude-design-tips]

## Design systems (tips 2 and 19)

- Ask Claude to build one from your website, a deck or screenshots. You can also borrow from style libraries and mix, for example fonts from one and colors from another.[^ben-19-claude-design-tips]
- Claude saves it as an editable live artifact. It can be turned into a skill invoked as `/design-system` (the transcript says "scale", read here as "skill").[^ben-19-claude-design-tips]
- It covers brand guidelines only. Layout, structure, components and feel differ by use case.[^ben-19-claude-design-tips]
- With several use cases (slides, carousels, landing pages, motion graphics), keep a separate system per use case, or a style guide per use case inside the main one.[^ben-19-claude-design-tips]

A design system here is a file of colors, fonts, logo and preferred components, reused across use cases. With no brand yet, build one from references: give Claude the Refero Styles link and your business, have it shortlist close matches, and mix them. Pick a distinctive font (Fontshare, Fontjoy), since the default is a quick tell of AI design. Claude saves the system in settings under design systems and uses it by default most of the time.[^ben-claude-design-2]

## References (tip 3)

Collect four or five per use case and say what to take from each, such as layout from one and components from another. Claude can also search for them if told the deliverable, goal and business. See [design resources](design-resources-for-claude.md).[^ben-19-claude-design-tips]

## Style vocabulary (tip 14)

Words like "clean" or "modern" tend to give average results. Use named styles (Y2K, Frutiger Aero), or ask Claude to suggest five that fit.[^ben-19-claude-design-tips]

## Assets (tips 12 and 15)

- Fix one icon set, such as Lucide or Phosphor, and record it as a design system rule.[^ben-19-claude-design-tips]
- Fetch real logo files instead of letting Claude draw them.[^ben-19-claude-design-tips]
- Request SVG for anything Claude draws, and supply references as SVG. Parts can be edited, recolored or animated without a redraw, and it stays sharp at any size.[^ben-19-claude-design-tips]

## Relationships

- Uses: [Design resources for Claude](design-resources-for-claude.md).
- Detailed in: [Building and reusing a design system in Claude Design](claude-design-system.md), which disagrees on whether components belong in the system.
- Applied in: [landing pages](claude-landing-page-design.md) and [demos and motion graphics](claude-video-production.md).
- Feeds: [Iterating on Claude designs](claude-design-iteration.md), where output is compared and corrected.

[^ben-19-claude-design-tips]: [19 tips to level up your Claude designs](../raw/19-tips-to-level-up-your-claude-designs-in-17-min.md), video transcript. The file has no headings or timestamps, so "tip N" counts the tips in spoken order.
[^ben-claude-design-2]: [Claude Design 2.0 is unbelievably good](../raw/claude-design-2.0-is-unbelievably-good-%28master-it-in-17-min%29.md), video transcript by Ben. No headings or timestamps; locator is the design system passage in the introduction.
