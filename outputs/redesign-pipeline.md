# Redesigning with Claude Design from screenshots and descriptions

The wiki has no documented workflow for redesigning from a set of screenshots organized by folder. The steps below are **my synthesis** of related concepts. The features cited all come from tutorial videos and have not been verified. I did not open `raw/`.

**Core principle:** screenshots show *what exists now*, descriptions say *what it needs to do*, and the design system decides *what the new UI looks like*. If you don't spell this out, Claude can easily copy the old UI.

## 1. Prepare the materials

For each page, keep the screenshots and description together:

```text
redesign/
  00-brief.md          # product, users, goals, what must not change
  brand/               # logo, fonts, icons
  references/          # 4–5 examples you like, noting what to take from each
  01-login/   screenshots + page.md
  02-dashboard/ ...
```

Each `page.md` should have:
- Purpose and primary action
- Required content and data
- States: empty, error, loading
- **Keep**, **current problems** and **desired outcome**

Note the good points as well as the bad ones, otherwise Claude may redo everything and lose the parts that already work ([iteration](wiki/claude-design-iteration.md)). Mask real customer data in the images before uploading.

## 2. Create the design system first

Go to claude.ai/design → design system menu → create new ([design system](wiki/claude-design-system.md)).

- **Keeping the brand, only refreshing the UI:** upload the logo, fonts and the 3–5 most representative screenshots.
- **Changing the style completely:** upload the logo and references, but **do not include the old screenshots here**, because everything uploaded is treated as brand truth.

```text
Create a design system for [product], for [users], with a [specific adjectives] feel.
Include: color palette, type scale, spacing tokens, and these components:
button, form field, card, table, navigation, modal.
Use a single icon set: Lucide.
Do not use a cream background, serif headlines with italic words, or an orange-brown accent.
```

Review it carefully and make corrections at this step, before building any screens.

## 3. Audit the old UI

Create a project that uses the new design system, then attach the brief and the materials for the main pages:

```text
These are screenshots of the CURRENT UI and a description of each page.
Do not design anything yet. Please:
1. List the UX/UI problems on each page, ranked by severity.
2. Point out inconsistent patterns across pages.
3. Propose a shared layout and navigation.
4. Ask me about anything unclear.
```

## 4. Pilot one page

Choose a representative page, usually the dashboard or the page with the most components:

```text
Redesign the Dashboard page using the existing design system.
- Use the screenshots only to understand content and functionality. Do NOT copy their layout or style.
- Keep all the functionality in page.md. Do not invent data or features.
- Create 3 options: (A) close to the old layout, (B) optimized for the primary task, (C) bolder.
- Show desktop and mobile side by side.
```

## 5. Refine and settle on a direction

| Mode | Use when |
| --- | --- |
| **Chat** | Changing structure or layout |
| **Comment** | Fixing one specific element |
| **Edit** | Adjusting size, color or spacing yourself, no prompt needed |

## 6. Build the remaining pages

Work flow by flow, about 2–4 pages at a time:

```text
Apply the layout and components from the approved Dashboard to pages [X], [Y].
Do not create new styles or components if the design system already has them.
Follow the attached page.md files for content and functionality.
```

Save recurring feedback in `designfeedback.md` to attach next time, because the sources disagree on whether Claude remembers earlier feedback.

## 7. Review and hand off

- Check each page against its `page.md`: is any functionality missing, or any content made up?
- Ask it to **"create a working prototype"** so you can click through the flows ([prototypes](wiki/claude-design-prototypes.md)).
- Export → hand off to Claude Code, with instructions to keep the styling unchanged. Routing, backend and real data are additional work ([code handoff](wiki/claude-design-code-handoff.md)).

## Limits to know about

- The wiki does not say whether Claude Design accepts whole folders or limits the number of files. The safe approach is to attach files page by page.
- Claude Design shares its usage allowance with Claude chat, so avoid submitting every page at once.
- Don't expect exported files to have layers you can take apart in other design software ([deliverables](wiki/claude-design-deliverables.md)).

If you give me the folder path, I can read the images and descriptions, then write `00-brief.md`, standardize the `page.md` files and draft a prompt for each page. Do you want to **keep the current brand** or **change the style completely**?