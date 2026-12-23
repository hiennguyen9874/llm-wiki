---
type: Concept
title: Iterating on and reviewing Claude designs
description: Workflow for comparing, correcting, auditing and reusing Claude design output while limiting token cost.
tags: [design, claude, workflow]
status: stable
created: 2026-12-23
generated: { by: llm-wiki-agent/1, at: 2026-12-23T16:06:08Z }
stale_after: 2027-06-21
sources:
  - id: ben-19-claude-design-tips
    resource: ../raw/19-tips-to-level-up-your-claude-designs-in-17-min.md
    kind: transcript
    title: 19 tips to level up your Claude designs in 17 min
  - id: ben-claude-design-2
    resource: "../raw/claude-design-2.0-is-unbelievably-good-(master-it-in-17-min).md"
    kind: transcript
    title: Claude Design 2.0 is unbelievably good (master it in 17 min)
  - id: shopify-claude-design
    resource: ../raw/how-to-use-claude-design-like-a-pro.md
    kind: transcript
    title: How to use Claude Design like a pro
  - id: jamie-beginners-guide
    resource: "../raw/the-new-claude-design---complete-beginner%27s-guide.md"
    kind: transcript
    title: "The new Claude Design: complete beginner's guide"
---

Good designs usually take several rounds. Compare variations side by side, give targeted feedback, edit small things directly, audit against external criteria and keep approved results for reuse. This is reported advice, mainly from one practitioner (Ben),[^ben-19-claude-design-tips] plus a Shopify tutorial[^shopify-claude-design] and a beginner walkthrough.[^jamie-beginners-guide]

## First pass

- Before building, Claude may show a form of mostly tappable questions, written per project, with a "decide for me" option on nearly every one; a second round can follow. The speaker calls careful answers the biggest difference between generic and good results.[^jamie-beginners-guide]
- Claude narrates its build steps and fixes issues it finds before showing the result.[^jamie-beginners-guide]
- Then refine by saying what bothers you. One sentence with three complaints (white space, headline size, warmth) was handled as three fixes. Bugs can be reported the same way ("logo isn't showing"); the cause was a cream logo on a dark header.[^jamie-beginners-guide]

## Compare and adjust (tips 4, 5, 7)

- Ask for a design canvas artifact (`/design`): a board showing variations side by side, with element comments, manual edits and export.[^ben-19-claude-design-tips]
- Request several variations, each with a different angle. This costs more tokens. The speaker generates 40 per video thumbnail.[^ben-19-claude-design-tips]
- Ask for a tweak panel of sliders and switches, naming what to vary (light/dark mode, hero image, font size, card color), to avoid a prompt per small change.[^ben-19-claude-design-tips]

## Image variations

For thumbnails, carousels, infographics and ads, the speaker blames disappointment mainly on too few variations and on using code where an image model is needed. Code suits simple or text-only graphics; photorealistic people, products and settings need an image model.[^ben-claude-design-2]

- Prompt with design system and brand assets (including photos of products and people), references (ideally your best-performing posts), a brain dump of the message and a generous variation count. He often asks for 50 thumbnail concepts after having Claude read the video transcript.[^ben-claude-design-2]
- Put code-drawn output on a design canvas to edit text. Put image-model output in a live artifact where you select favorites and refer to them by number.[^ben-claude-design-2]
- Once a result is good, turn the process into a skill.[^ben-claude-design-2]

## Feedback (tip 6)

- Comment on the exact elements and send the comments together.[^ben-19-claude-design-tips]
- Say what is right as well as wrong, or Claude may redo the whole design and lose the good parts.[^ben-19-claude-design-tips]
- Use comparisons for feelings: "like a tech startup, now it feels like a corporate bank".[^ben-19-claude-design-tips]
- Give a checklist to self-check against: matches the reference, clear hierarchy, one icon library.[^ben-19-claude-design-tips]

## Three editing modes in Claude Design

| Mode | Use for |
| --- | --- |
| Chat | Structural changes, such as rebuilding a hero section; voice dictation works for a brain dump[^shopify-claude-design] |
| Comment | One targeted fix: mark the element, describe the problem, send[^shopify-claude-design] |
| Edit | Direct drag, resize, alignment, font, color, size, spacing and underlying code, without a prompt[^shopify-claude-design] |

- Name the component: "change the footer background to our navy", not "make this look more on brand".[^shopify-claude-design]
- If inline comments are ignored, paste the feedback into chat.[^shopify-claude-design]
- The toolbar (comment, tweaks, present, edit, share) is reported to work the same on every design type. Direct edits and comments fix one thing in one place; chat and tweaks change the bigger picture. Asking for "a bunch of tweaks" surfaces options you had not considered.[^jamie-beginners-guide]

## Review before publishing (tips 13, 16, 17)

- Read all copy. Without supplied facts, Claude invented a street address and a website on a flyer. In a later deck it asked for missing prices instead, so neither behavior should be assumed.[^jamie-beginners-guide]
- View mobile next to desktop, especially for landing pages and app UI.[^ben-19-claude-design-tips]
- Check against public guidelines: Apple Human Interface Guidelines, Material Design, Vercel web design guidelines.[^ben-19-claude-design-tips]
- Delegate critique to a design skill, since authors go blind to problems and Claude tends to rate its own work too positively.[^ben-19-claude-design-tips]

## Cost (tip 10)

Plan and build the first version with a strong model (Fable or Opus), then make small edits with a cheaper one. Do this in a new chat on the same artifact: switching mid-chat makes the cheaper model reread the whole conversation at full price. This pricing behavior is unverified.[^ben-19-claude-design-tips]

A related pattern: get one good result with Fable, save the process as a skill, and run repeats on a cheaper model such as Opus for similar quality at far lower price. The quality and price claim is untested.[^ben-claude-design-2]

The model picker is reported to default to Sonnet, with an effort setting for harder jobs; the top model costs extra credits and is called unnecessary for everyday design.[^jamie-beginners-guide]

## Compounding (tips 11 and 18)

- Claude does not remember liked designs or past corrections by default. Keep a feedback file and a live artifact of approved work to reuse as references, all in one project or folder.[^ben-19-claude-design-tips]
- With Claude Projects, a coordinator agent runs parallel threads that share memory and artifacts. It can review each thread's design and return it until it meets the bar (the speaker uses 9/10), saving feedback to a file such as `designfeedback.md`.[^ben-19-claude-design-tips]

## Contradictions

Whether corrections are remembered:

- The Shopify video says project-level feedback carries forward into every future design in that project.[^shopify-claude-design]
- Ben says Claude does not remember liked designs or past corrections by default, and keeps a feedback file.[^ben-19-claude-design-tips]

The claims may differ in scope (project versus default behavior); neither was tested.

Which model to start with:

- Ben plans and builds the first version with a strong model.[^ben-19-claude-design-tips]
- Jamie stays on the default Sonnet for everyday design work.[^jamie-beginners-guide]

## Relationships

- Depends on: [Steering Claude toward distinctive designs](claude-design-direction.md).
- Uses: [Design resources for Claude](design-resources-for-claude.md).

[^ben-19-claude-design-tips]: [19 tips to level up your Claude designs](../raw/19-tips-to-level-up-your-claude-designs-in-17-min.md), video transcript. The file has no headings or timestamps, so "tip N" counts the tips in spoken order.
[^ben-claude-design-2]: [Claude Design 2.0 is unbelievably good](../raw/claude-design-2.0-is-unbelievably-good-%28master-it-in-17-min%29.md), video transcript by Ben. No headings or timestamps; locator is the sections on model cost and image generation.
[^shopify-claude-design]: [How to use Claude Design like a pro](../raw/how-to-use-claude-design-like-a-pro.md), Learn With Shopify video transcript, presenter transcribed as Margaret Lefton; URL and date not captured. No headings or timestamps; locator is chapter 4 (edit and refine) and chapter 8 (mistakes). On-screen results are not in the transcript, and the video promotes Shopify.
[^jamie-beginners-guide]: [The new Claude Design: complete beginner's guide](../raw/the-new-claude-design---complete-beginner%2527s-guide.md), video transcript; presenter gives the name Jamie; URL and date not captured, title taken from the filename. Locator: lines 13-51, 112-116, 124-158 of the raw file. On-screen results are not in the transcript. "Claw" is read as "Claude".
