---
type: Concept
title: Producing demos and motion graphics with Claude
description: Storyboard-first workflows for product demos, video ads, motion graphics and video editing with Claude.
tags: [design, claude, video, workflow]
status: stable
created: 2026-12-23
generated: { by: llm-wiki-agent/1, at: 2026-12-23T16:05:00Z }
stale_after: 2027-06-21
sources:
  - id: ben-claude-design-2
    resource: "../raw/claude-design-2.0-is-unbelievably-good-(master-it-in-17-min).md"
    kind: transcript
    title: Claude Design 2.0 is unbelievably good (master it in 17 min)
---

Claude builds animation in code and can edit footage, while external models supply realistic media. The common pattern is references and context, an approved storyboard, then animation and rendering, saved as a skill. These are one practitioner's reported results; nothing was reproduced here.[^ben-claude-design-2]

## Product demos and ads

Put in the prompt:[^ben-claude-design-2]

- The design system, plus one or two demo videos as style and pace references (Product Hunt, a product video examples library, or Meta Ad Library for physical products).
- What the product does, who it is for, their pain points and the intended feel.
- For software, the few most important features and where each lives in the app. Claude can screenshot those screens and rebuild them in code, and locations save search tokens. Each extra feature lengthens the demo and makes it harder to follow.

Physical products need real product photos, or generated ones (the speaker finds GPT Image 2.6 most realistic). Approve a storyboard before the slow generation step, then add voice-over, music, sound effects or B-roll.[^ben-claude-design-2]

## Motion graphics and video editing

1. Make a separate video design system from video or animation references; video needs different components from a website.[^ben-claude-design-2]
2. Feed in raw video and audio and transcribe with word-level timestamps (for example Whisper, installed locally), so graphics can be timed to words. Claude can then cut pauses and mistakes.[^ben-claude-design-2]
3. Request a storyboard as a live artifact: each frame next to its script sentence or paragraph, with comments. The speaker's team asks for two or three variations per frame.[^ben-claude-design-2]
4. After approval, animate. Tell Claude to use Opus subagents; otherwise it spawns Fable subagents, which can be expensive.[^ben-claude-design-2]
5. Preview the first output as HTML in HyperFrames, iterate, and render last because rendering is slowest.[^ben-claude-design-2]
6. Optionally have a video model (Seedance 2.5) change lighting, camera angles or background, or add B-roll.[^ben-claude-design-2]
7. Save the process as a skill; later runs can use a cheaper model such as Opus or Sonnet.[^ben-claude-design-2]

## Media and rendering

Realistic music and B-roll need external models. Suggested through Higgsfield: ElevenLabs v4 (voice), ElevenLabs Music v2.5, a sound effect model transcribed as "Mirroro" (Claude can also build effects itself) and Seedance 2.5 (video). The speaker also renders on Higgsfield's cloud computer, reported as free, to keep the local machine usable.[^ben-claude-design-2]

Model names and versions are as transcribed; spellings such as Seedance ("Cance"), Higgsfield ("Hicksfield") and ElevenLabs ("11laps") are agent corrections.[^ben-claude-design-2]

## Relationships

- Depends on: [Steering Claude toward distinctive designs](claude-design-direction.md).
- Uses: [Design resources for Claude](design-resources-for-claude.md).
- Related: [Iterating on Claude designs](claude-design-iteration.md).

[^ben-claude-design-2]: [Claude Design 2.0 is unbelievably good](../raw/claude-design-2.0-is-unbelievably-good-%28master-it-in-17-min%29.md), video transcript by Ben. No headings or timestamps; locator is the sections on product demos and on motion graphics and video editing.
