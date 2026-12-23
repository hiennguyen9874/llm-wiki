---
type: Concept
title: Designing landing pages with Claude
description: What to put in a Claude landing page prompt and how to refine the result with variations, audits, generated media and scroll animation.
tags: [design, claude, workflow]
status: stable
created: 2026-12-23
generated: { by: llm-wiki-agent/1, at: 2026-12-23T16:05:04Z }
stale_after: 2027-06-21
sources:
  - id: ben-claude-design-2
    resource: "../raw/claude-design-2.0-is-unbelievably-good-(master-it-in-17-min).md"
    kind: transcript
    title: Claude Design 2.0 is unbelievably good (master it in 17 min)
  - id: shopify-claude-design
    resource: ../raw/how-to-use-claude-design-like-a-pro.md
    kind: transcript
    title: How to use Claude Design like a pro
---

To avoid a generic page or endless iteration, start with a prompt that carries brand, structural references, goal and copy direction, then compare variations and audit. These are reported recommendations, mainly one practitioner's,[^ben-claude-design-2] plus a Shopify tutorial,[^shopify-claude-design] untested here.

## Prompt contents

1. The design system, so the page matches the brand.[^ben-claude-design-2]
2. Reference pages. Once style is settled by the design system, pick them for page structure: section order, hero layout, placement of proof and call to action (CTA). Lapa Ninja supplies full-page screenshots; 21st.dev supplies single components and sections.[^ben-claude-design-2]
3. The site goal: product or service context, main CTA and target audience.[^ben-claude-design-2]
4. Copy instructions, since AI-written copy is called the second-easiest tell of an AI site. Have Claude study the top five players in the niche, note how they explain the offer and write headlines, and start from that.[^ben-claude-design-2]

A shorter checklist for a first prompt is goal, layout, content and audience, in a blank project for a website:[^shopify-claude-design]

> Build a landing page for an apparel brand. Hero section up top with our best seller front and center. A three-column feature section and a footer with an email sign-up. The audience is gift shoppers, so keep it warm, not corporate.

"Make me a landing page for my store" tends to give a generic result. Answer Claude's clarifying questions, and do not expect the final design from one prompt.[^shopify-claude-design]

## Refine

- Ask for two or three variations on a design canvas. It costs more tokens but raises the chance one is close.[^ben-claude-design-2]
- Run the `impeccable` skill on the first version to audit and fix hierarchy, spacing, fonts and accessibility.[^ben-claude-design-2]
- Then add images, video or scroll animation. For scroll animation, give Claude the story it should tell and storyboard it first.[^ben-claude-design-2]

The speaker's example: a mascot's to-do list whose items (product features) tick off on scroll and end on the CTA, with a Seedance hero video and a GPT Image mascot generated through Higgsfield.[^ben-claude-design-2]

## Relationships

- Depends on: [Steering Claude toward distinctive designs](claude-design-direction.md).
- Uses: [Design resources for Claude](design-resources-for-claude.md), including the image and video connector.
- Refined by: [Iterating on Claude designs](claude-design-iteration.md).
- Followed by: [interactive prototypes](claude-design-prototypes.md) and [export and sharing](claude-design-deliverables.md).

[^ben-claude-design-2]: [Claude Design 2.0 is unbelievably good](../raw/claude-design-2.0-is-unbelievably-good-%28master-it-in-17-min%29.md), video transcript by Ben. No headings or timestamps; locator is the section on websites and landing pages.
[^shopify-claude-design]: [How to use Claude Design like a pro](../raw/how-to-use-claude-design-like-a-pro.md), Learn With Shopify video transcript, presenter transcribed as Margaret Lefton; URL and date not captured. No headings or timestamps; locator is chapter 3 (first prompt). On-screen results are not in the transcript, and the video promotes Shopify.
