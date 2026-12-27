---
type: Concept
title: Pi Roam Plugin UI Design
description: A third-party guide to Pi Roam plugin interfaces, covering where UI lives, state and keyboard behavior, host controls, theming, and host limits on icons and READMEs.
tags: [ml, agents, coding-agents, pi]
status: stable
created: 2026-12-27
generated: { by: llm-wiki-agent/1, at: 2026-12-27T08:00:00Z }
stale_after: 2027-03-27
sources:
  - id: roam-design
    resource: ../raw/design/index.md
    scope: ../raw/design/
    kind: documentation
    title: Designing Pi Roam plugins (rcarmo/pi-roam-plugins)
---

# Pi Roam Plugin UI Design

The design guide of the [community plugin catalogue](pi-roam-community-plugin-catalogue.md) advises plugin authors to use [Pi Roam](pi-roam.md)'s own controls and design tokens, make state and ownership visible, keep keyboard focus in the current task, and preview anything before it is sent to the agent. Everything here is **reported** by that guide and was not checked against Pi Roam's code. **Synthesis:** it is a third party's convention for its own plugins, not an Earendil requirement, except where it describes host behavior.[^roam-design]

## Where the UI lives

| Need | Place |
| --- | --- |
| Work beside a conversation | Session side pane |
| An object people return to, such as a System Map | Workspace Thing |
| A personal default | Preferences |

- Opening a pane should not run a command, create a shell, or change the underlying object.
- A close request names a view, not its contents: match session, area, and route. Leave dirty or saving drafts open.[^roam-design]

## State, keyboard, and sending

- **Drafts.** Keep a local draft apart from saved state. For live collaborative text use the host's `TextEditor` with `useCollabText`. When saving a revisioned draft, check the revision and keep the person's edits if another viewer saved first.
- **Loading and empty states.** Distinguish loading, empty, and refused reads. Show when a reading was sampled, and plot missing samples as gaps rather than zero.
- **Keyboard.** Use the host's `Menu` and `Popover`. Escape dismisses and returns focus to the trigger; if the row was removed, focus the next row or a heading. Give icon buttons a translated accessible name. In read-only panes, mark content `data-selectable` and keep controls outside it.
- **Send to Agent.** Check source access and conversation Send separately, show exactly what will leave the pane, and keep that preview stable while readings change. **Send** queues a follow-up; **Post to chat** starts no turn, but the agent can read it in the next digest.[^roam-design]

## Host controls by task

"Host" is Pi Roam. Elanor is the component library the guide pairs with it.[^roam-design]

| Task | Control |
| --- | --- |
| Name a screen | `TitleRow`; omit it if the tab already names the pane |
| Space a group | Elanor `Stack` with a named `gap` |
| Group settings | `RowList` with `CheckRow`, `PickRow`, `ValueRow`, `RowNote` |
| Filter as you type | `SearchField` with a translated `clearLabel` |
| Few choices | Elanor `SegmentedControl`; compact view targets use `Dropdown` |
| Form field | Elanor `Field.Root`, `Field.Label`, `Input` or `TextArea` |
| Action | Elanor `Button` or `IconButton` |
| Destructive action | `ConfirmPopover` for a row, else `ConfirmSheet` |
| Loading | `Button` with `pending` for actions; `WorkingMark` (from `@earendil-works/pi-roam/v1/web/transcript`) for data |
| Missing content | `ErrorLine` (failed action), `NotAvailable`, or Elanor `EmptyState` |
| Collaborative text or Markdown | `TextEditor` with `useCollabText` |

Use a host control directly when it does the job. Keep special behavior local until two plugins need it, then extract the shared part with its styles and move both together. Keep browser code apart from server and worker code (see [facets](pi-roam-runtime-architecture.md)); each plugin still decides what a person can read, what an action does, and where to navigate.[^roam-design]

## Theming

Use the host's semantic tokens for text, surfaces, spacing, and type, for example `var(--semantic-color-text-secondary)`. The catalogue website's own palette and fonts do not belong in plugin panes. Check narrow and wide panes in light and dark. A theme change with a field focused should keep draft, selection, and focus; charts and canvases should update, while images and documents keep their original colors.[^roam-design]

## Host limits on icons and READMEs

These are the guide's statements about Pi Roam itself.[^roam-design]

- **Plugin list icon.** **Settings → This Pi → Plugins** reads `plugin.json` without running plugin code. `"icon"` maps only to a built-in table of 87 Material icons (`PLUGIN_ICONS`), falling back to `"shapes"`.
- **README rendering.** **Settings → Plugins** renders `README.md` with raw HTML disabled: inline `<svg>` prints as text, `data:` image URLs become alt text, and the `img-src 'self' data: blob:` content security policy blocks external images. Keep READMEs plain CommonMark.

## Relationships

- Part of: [Pi Roam Plugins and Widgets](pi-roam-plugins-and-widgets.md)
- Published by: [Pi Roam Community Plugin Catalogue](pi-roam-community-plugin-catalogue.md)

## Coverage and limits

The captured page text was read; it has no publication or capture date, and the upstream page and its links (component previews, component guide, pane matrix, plugin source) were not fetched. The guide cites 18 component previews that are not in the capture. Coverage of the icon sheet and catalogue styling is recorded in the [catalogue page](pi-roam-community-plugin-catalogue.md).[^roam-design]

[^roam-design]: rcarmo/pi-roam-plugins, [Designing Pi Roam plugins](../raw/design/index.md), <https://rcarmo.github.io/pi-roam-plugins/design/>, undated. Locators: "Reusable components"; "UX design paradigms" and its subsections; "Plugin controls and themes" and "Host controls by task"; "Plugin Integration & Maintainer Attribution", items 1 and 3.
