---
title: "Designing Pi Roam plugins"
site: "pi-roam-plugins"
source: "https://rcarmo.github.io/pi-roam-plugins/design/"
domain: "rcarmo.github.io"
language: "en"
description: "Choose reusable components, follow Pi Roam interaction patterns and explore the catalogue design system."
word_count: 2562
---

## Reusable components

Viewer uses three controls for related tasks. Choose a control based on what changes and how long the choice should last.

| Task | Use | Who owns the result? |
| --- | --- | --- |
| Set a default backdrop | Pi Roam `PickRow` in preferences | The person’s saved preference |
| Change this view’s backdrop | [Target picker](https://rcarmo.github.io/pi-roam-plugins/components/#target-picker) | The open view |
| Complete a workspace path | [Workspace file finder](https://rcarmo.github.io/pi-roam-plugins/components/#workspace-finder) | The plugin checks access before opening a file |

Use a host control directly when it already does the job. Keep specialised behaviour local until two plugins need it. Extract the part they share, including its styles, and move both consumers together. A visual resemblance alone does not justify a new abstraction.

The [component guide](https://github.com/rcarmo/pi-roam-plugins/blob/main/shared/README.md) explains how to publish a preview. Keep browser code separate from server and worker code. Each plugin still decides what a person can read, what an action does and where to navigate.

[Explore all 18 component previews →](https://rcarmo.github.io/pi-roam-plugins/components/)

## UX design paradigms

### Choose where the work lives

Use a session side pane for work beside a conversation. Use a workspace Thing for an object people can return to, such as a System Map. Put personal defaults in preferences. Opening a pane should not run a command, create a shell or change the underlying object.

A close request names a view, not its contents. Match the session, area and route. Leave dirty or saving drafts open. The [pane matrix](https://github.com/rcarmo/pi-roam-plugins/blob/main/PANE-CAPABILITIES.md) lists each plugin’s tools and sharing limits.

### Make state and ownership visible

Keep a local draft apart from saved state. [Markdown source](https://rcarmo.github.io/pi-roam-plugins/components/#markdown-source) edits a draft. For live collaborative text, use Pi Roam’s `TextEditor` with `useCollabText`. When saving a revisioned draft, check the revision and keep the person’s edits if another viewer saved first.

Distinguish a loading view, an empty result and a refused read. Use Pi Roam’s built-in `WorkingMark`, the comet from chat and the sidebar. [Loading status](https://rcarmo.github.io/pi-roam-plugins/components/#loading-status) pairs it with a translated label for a pane or report. Use Elanor’s `pending` state for an action button. Show when a reading was sampled. Keep missing samples as gaps rather than plotting zero. A [resource dashboard](https://rcarmo.github.io/pi-roam-plugins/components/#resource-dashboard) lets people filter one section without losing their place in another.

### Keep the keyboard in the current task

Use Pi Roam’s `Menu` and `Popover` wrappers. Escape should dismiss the surface and return focus to the trigger. If the action removed that row, focus the next row or a heading. Give icon buttons a translated accessible name. In read-only panes, mark the visible content with `data-selectable` and keep controls outside the selection.

### Review before sending

Use [Send to Agent](https://rcarmo.github.io/pi-roam-plugins/components/#send-to-agent) beside the selection or in the pane toolbar. Check source access and conversation Send separately. Show exactly what will leave the pane. Keep the preview and note stable while readings change. **Send** queues a follow-up. **Post to chat** does not start a turn, but the agent can read it in the next digest.

## Plugin controls and themes

Use the host’s semantic tokens for text, surfaces, spacing and type. For example, use `var(--semantic-color-text-secondary)` for supporting text and `var(--semantic-dimension-space-gap-small)` between related controls. The catalogue’s palette and type scale belong to the website, not to plugin panes.

Check narrow and wide panes in both schemes. Change the theme with a field in focus. The draft, selection and focus should survive the change. Check that charts and canvas drawings update too, and preserve the original colours of images and documents.

Host controls by task

| Task | Control | Example |
| --- | --- | --- |
| Name a screen in a pane | Pi Roam `TitleRow`. Omit a repeated heading when the session tab or phone strip already names the pane. | [System Map](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/systemmap/spec.web.tsx), [Usage](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/usage/web.tsx) |
| Space a group of controls | Elanor `Stack` with a named `gap`. | [Editor preferences](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/editor/web.tsx) |
| Group settings | Pi Roam `RowList` with `CheckRow` for a tick box, `PickRow` for a choice and `ValueRow` for a value or embedded control. Use `RowNote` for guidance. | [Editor](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/editor/web.tsx) |
| Filter a list as the person types | Pi Roam `SearchField`. Supply a translated `clearLabel` and set `autoFocus={false}` if opening the pane should leave focus elsewhere. | [Themes](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/themes/web.tsx), [resource cards](https://github.com/rcarmo/pi-roam-plugins/blob/main/shared/resource-dashboard/resource-section.tsx) |
| Show a small set of choices side by side | Elanor `SegmentedControl`. For a compact list of view targets, [TargetPicker](https://rcarmo.github.io/pi-roam-plugins/components/#target-picker) uses Elanor `Dropdown`. | [Usage time ranges](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/usage/web.tsx), [Viewer backdrops](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/viewer/backdrop-picker.tsx) |
| Label a form control | Elanor `Field.Root` and `Field.Label` with `Input` or `TextArea`. Use `Field.Control` with `type="number"` for native numeric validation. Give a group of controls a `fieldset` and `legend`. | [Telemetry ports](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/telemetry/web.tsx), [refresh interval](https://github.com/rcarmo/pi-roam-plugins/blob/main/shared/resource-dashboard/refresh-field.tsx) |
| Run an action | Elanor `Button` for text or `IconButton` with a translated `aria-label` for an icon or symbol. | [Office zoom controls](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/office/office-controls.tsx) |
| Confirm a destructive action | Pi Roam `ConfirmPopover` for a row action or `ConfirmSheet` when there is no row to anchor it to. | [Remove a task](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/scheduler/scheduler-pane.tsx), [clear the delivery log](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/notify/notify-pane.tsx) |
| Show indeterminate loading | Use Elanor `Button` with `pending` for actions; use Pi Roam’s `WorkingMark` from `@earendil-works/pi-roam/v1/web/transcript` for data loads, or [Loading status](https://rcarmo.github.io/pi-roam-plugins/components/#loading-status) to add a label. | [Usage](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/usage/web.tsx), [Draw.io](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/drawio/drawio-view.tsx) |
| Show why content is missing | Pi Roam `ErrorLine` for a failed action or `NotAvailable` for unavailable content. Use Elanor `EmptyState` for a view with no content. | [Viewer](https://github.com/rcarmo/pi-roam-plugins/blob/main/plugins/viewer/viewer-view.tsx) |
| Edit collaborative plain text or Markdown | Pi Roam `TextEditor` with `useCollabText`. | [Host component source](https://github.com/earendil-works/pi/blob/v1.11.0/apps/roam/src/api/v1/web/text-editor.ts) |

## Catalogue design system

Pi Mosaic & Wire gives the same plugin a recognisable shape in the catalogue, a compact pane and a shared link. The wire drawing identifies the tool even without colour. The mosaic cells group related plugins. At small sizes, removing the tile and registration marks leaves more room for the drawing.

The catalogue uses Pi Roam’s Niphra fonts on warm neutral surfaces. A narrow reading column keeps paragraphs easy to follow. Tables, screenshots and diagrams can extend beyond it so their labels remain legible. Adaptive pages and SVGs follow the system scheme. A social network that only accepts a fixed image gets a PNG.

![Pi Mosaic & Wire icon sheet](assets/contact-sheet.svg)

Open the adaptive icon sheet · Full specification

1\. Dual-Scheme Color & Surface Tokens

The catalogue and adaptive SVGs set `color-scheme: light dark`, use light colours by default and switch under `@media (prefers-color-scheme: dark)`. `scripts/check-icons.ts` rejects colours outside the icon palette.

### Icon Tokens (--pmw-\*)

Pi Mosaic & Wire combines the pixel grid from Pi Roam Home (`AppTile` and `intro-blocks.ts`) with 1.8 px line drawings. The grid leaves 1 px between cells.

| Token | Light Mode (`:root`) | Dark Mode (`prefers-color-scheme: dark`) | Role |
| --- | --- | --- | --- |
| `--pmw-bg` | `#F7F7F5` | `#16181F` | Squircle instrument tile fill (`x="2" y="2" width="60" height="60" rx="14"`) |
| `--pmw-frame` | `#D4D7DF` | `#2B3240` | Outer `1.5px` squircle stroke & `1.2px` corner registration crosshairs |
| `--pmw-wire` | `#1D2330` | `#B8C4D6` | `1.8px` monoline structural wireframe (**dark lines on light; light lines on dark**) |
| `--pmw-coral` | `#E26B63` | `#F08F88` | Active focal core, Tier 1 (`CORE`) |
| `--pmw-blue` | `#3683AA` | `#4D9ABF` | Primary structural data, Tier 3 (`STUDIO`) |
| `--pmw-yellow` | `#DC9D26` | `#F1BE58` | Time, energy, spark, Tier 2 (`OBS`) |
| `--pmw-cyan` | `#45A3AE` | `#83CCD2` | Secondary flow, starter (`SEED`), network |
| `--pmw-green` | `#469B6E` | `#6AB98E` | Healthy state, storage, Tier 4 (`INFRA`) |
| `--pmw-violet` | `#8471BE` | `#A798D6` | Channels, synthesis, Tier 5 (`BRIDGE` / `LAB`) |
| `--pmw-claw` | `#D64D3B` | `#E05A47` | High-priority alert pips & brand accents |

### Web Catalog Surface Tokens (build.ts)

Surfaces use warm-achromatic graphite steps (aligned with `@earendil-works/design-tokens` `graphite-10..900`) rather than blue-saturated SaaS slates:

| Variable | Light Mode (`:root`) | Dark Mode (`prefers-color-scheme: dark`) | Role |
| --- | --- | --- | --- |
| `--bg` | `#FCFCFA` | `#161615` | Page canvas (`graphite-10` / `graphite-900`) |
| `--surface` | `#F4F4F0` | `#1D1D1C` | Inset code blocks, wells, and table headers |
| `--card` | `#FFFFFF` | `#20201F` | Plugin cards and framed callouts |
| `--border` | `#E3E3DE` | `#2E2E2C` | Hairline rules and card borders |
| `--border-strong` | `#C5C5BD` | `#484844` | Interactive focus/hover borders |
| `--fg` | `#171716` | `#F2F2EE` | Primary ink |
| `--muted` | `#575752` | `#A8A8A2` | Secondary body text and summaries |
| `--subtle` | `#767670` | `#7E7E78` | Metadata timestamps, versions, and captions |

2\. Typography & Butterick Conventions

The catalogue follows Matthew Butterick’s *Practical Typography*. It self-hosts Pi Roam’s Niphra Serif, Sans and Mono from the pinned `@earendil-works/elanor-fonts` package. The build copies the original WOFF2 subsets and SIL Open Font License notices to `docs/assets/fonts/`. Browsers download only the subsets the page uses; the site makes no external font requests.

### Font Stacks

- **Titles & headings (`--font-serif`):** `"Niphra Serif", "Niphra Serif Fallback", Georgia, serif`
- **Body text, descriptions & UI (`--font-sans`):** `"Niphra Sans", "Helvetica Neue", Arial, sans-serif`
- **Code & Identifiers (`--font-mono`):** `"Niphra Mono", "SFMono-Regular", ui-monospace, Menlo, Monaco, Consolas, monospace`

### Typographical Rules

1. **Body Point Size & Leading:** Body text is set at `1.125rem` (`18px` desktop, `1.0625rem` mobile) with `1.54` line spacing.
2. **Line Length (Measure):** Prose paragraphs, hero introductions and documentation articles use the `42rem` reading column. Media and tables can extend past it.
3. **Restrained Heading Weights:** Serif `h1`–`h3` headings use **book weight (`font-weight: 400`)** with tight leading (`1.15`–`1.22`). Hierarchy comes from proportion, topical sans-serif eyebrows, and asymmetric vertical spacing (`margin-top: 2.2em; margin-bottom: 0.45em`), never heavy `700`–`800` bold display text.
4. **Tracked Uppercase Topicals Only:** All-caps sans-serif topicals (`eyebrow`, `tier-badge`, table `th`) carry **`0.065em–0.08em` letterspacing**. Lowercase serif and sans text never receives artificial letterspacing (`letter-spacing: normal`).
5. **OpenType Features & Figures:** Enable `font-kerning: normal` and `font-variant-ligatures: common-ligatures contextual` globally; use proportional lining numerals in running text and tabular lining numerals in tables, version badges and code.
6. **Real Punctuation & Understated Links:** Use true typographic punctuation (`—`, `’`, `“`, `”`, `←`) in generated copy. Style prose links with `1px` `text-underline-offset: 0.18em` rules in muted border/accent tones rather than high-saturation blue underlines.
3\. Dual-Scheme `64×64` SVG Icon Rules

Every icon is generated by `scripts/generate-icons.ts` in **three coordinated forms** (all verified by `bun run check:icons`):

1. **`assets/icons/<slug>.svg` & `plugins/<slug>/icon.svg` (System-Adaptive Standalone SVG):**
	- Contains a single root `<style>` token block setting Light `:root` custom properties (`#F7F7F5` tile + `#1D2330` dark lines) and switching automatically under `@media (prefers-color-scheme: dark)` (`#16181F` tile + `#B8C4D6` light lines).
2. **`assets/icons/light/<slug>.svg` (Static Light Variant):**
	- Pure attribute-only SVG with light background (`#F7F7F5`), `#D4D7DF` registration crosshairs, `#1D2330` dark wireframe lines, and light-balanced mosaic cells. Used in `<picture>` fallbacks (e.g., GitHub.com Markdown, whose image proxy strips internal SVG media queries) and light specimen wells.
3. **`assets/icons/dark/<slug>.svg` (Static Dark Variant):**
	- Pure attribute-only SVG with dark background (`#16181F`), `#2B3240` registration crosshairs, `#B8C4D6` light wireframe lines, and luminous mosaic cells. Used in `<source media="(prefers-color-scheme: dark)">` and dark specimen wells.

### 4-Layer Geometry (viewBox="0 0 64 64")

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64" fill="none">
  <!-- Optional adaptive :root / @media(prefers-color-scheme:dark) <style> in standalone icon.svg -->
  <!-- Layer 1: Squircle instrument tile -->
  <rect x="2" y="2" width="60" height="60" rx="14" fill="var(--pmw-bg, #F7F7F5)" stroke="var(--pmw-frame, #D4D7DF)" stroke-width="1.5"/>
  <!-- Layer 2: Blueprint corner registration crosshairs -->
  <path d="M10 13V10H13M54 13V10H51M10 51V54H13M54 51V54H51" stroke="var(--pmw-frame, #D4D7DF)" stroke-width="1.2" stroke-linecap="round"/>
  <!-- Layer 3: Precision 1.8px structural wireframe (dark in light mode, light in dark mode) -->
  <g stroke="var(--pmw-wire, #1D2330)" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" fill="none">
    ...
  </g>
  <!-- Layer 4: Lit 1px-gapped Pi Mosaic cells -->
  <rect x="..." y="..." width="5" height="5" rx="0.8" fill="var(--pmw-coral, #E26B63)"/>
</svg>
```

### Mandatory Constraints

- **Safe Zone:** Keep all wireframe and mosaic geometry inside `11..53` so nothing touches the corner registration crosshairs.
- **1px Mosaic Pitch & Perspective Facets:** Place axis-aligned `rx="0.8"` square cells (`2.8px–6px`) on a `pitch = cellSize + 1` grid with `>= 1.5px` clearance from wireframe strokes. For isometric 3D forms (`restic`), project `2×2` mosaic squares onto each parallelogram face as `<polygon points="…" fill="…"/>` facets preserving uniform `>= 1.4px` inter-tile and wireframe gaps. Limit each icon to **2–4** semantic cell colors.
- **Zero DOM ID Collisions:** Forbidden in all icon SVGs: `<defs>`, `id="..."`, `url(#...)`, `<linearGradient>`, `<radialGradient>`, `<filter>`, `<mask>`, `<clipPath>`, `<script>`, `<image>`, and `<text>`.
- **Byte Budget:** Every `.svg` icon must stay **`<= 2,560` bytes**.
4\. Social cards

`bun run build:site` generates 1280 × 640 cards for the catalogue home, the design and components pages and each shipped plugin. The layout takes its 80 px safe area and icon-plus-text composition from the [portfolio card generator](https://github.com/rcarmo/rcarmo.github.io/blob/master/build.ts). The cards use warm graphite surfaces and Pi Mosaic & Wire tiles, with Niphra Serif titles and Niphra Sans descriptions to match Pi Roam’s UI. A coloured pip and a text label identify the plugin tier.

Each card has three files in `docs/assets/og/`: `<name>.png` (light), `<name>-dark.png`, and `<name>.svg` (system-adaptive). The home card uses `index`. Open Graph and Twitter metadata point to the light PNG and supply alt text. The SVG outlines the same Niphra glyphs as the PNG, so it displays without a font request. The build uses resvg and the packaged Niphra fonts; it needs no browser or separate SVG conversion command.

5\. Plugin Integration & Maintainer Attribution

When implementing `plugins/<slug>/`:

1. **Adaptive SVG (`plugins/<slug>/icon.svg`):**
	- Synced from `assets/icons/<slug>.svg` via `bun run sync:icons`, with explicit `width="64" height="64"` and `viewBox="0 0 64 64"`.
		- Embedded directly as inline `<svg>` across the web catalog (`build.ts`) and OpenGraph cards.
		- *(Note on Pi Roam’s **Settings → Plugins** Markdown viewer: `plugins/chrome/plugin-view.tsx` renders `README.md` via `@earendil-works/elanor-markdown` with raw HTML disabled—`'svg'` is in `undrawnElements` and prints as `&lt;svg&gt;` text, `safeSrc()` strips `data:` URLs to plain alt text, and Pi Roam’s baseline `img-src 'self' data: blob:` CSP blocks external `https://` URLs. Keep `plugins/<slug>/README.md` pure text CommonMark without CSP workarounds.)*
2. **Theme-Adaptive React Component (`plugins/<slug>/icon.tsx`):**
	- Generated via `renderPluginIconTsx(slug, "<Pascal>Icon")` with `size = 20` default (matching `@earendil-works/elanor-icons-react`). At small UI sizes (`<= 24px`, such as `20px` sidebar navigation and command menu rows), it omits the outer squircle pill outline and corner registration ticks (`viewBox="8 8 48 48"`, `stroke="var(--pmw-wire, currentColor)"`) to sit natively beside Elanor icons; at larger sizes (`> 24px`), it renders the full 4-layer `64×64` tile.
3. **Host Manifest Token (`plugins/<slug>/plugin.json`):** Because Pi Roam’s **Settings → This Pi → Plugins** list inspects `plugin.json` *without executing plugin code*, it exclusively maps `"icon"` against Pi Roam’s built-in 87-icon Material `PLUGIN_ICONS` table (`shown-plugins.ts`) and falls back to `ShapesIcon` (`"shapes"`) when unset. Always choose a distinct semantic token from the roster below rather than `"shapes"`.
4. **Maintainer Metadata (`plugins/<slug>/package.json`):** Declare `"roam": { "owner": "<github-login>", "contributors": [...], "tags": [...] }`. `sync-catalog.ts` publishes `owner` and `contributors` into `catalog.json`, `build.ts` displays `@login` attribution chips, and `.github/workflows/triage-issues.yml` automatically applies `plugin:<slug>` and notifies `@owner` on matching new issues.

### Roadmap Icon Roster

| Issue | Slug | Plugin ID | Tier | Light / Dark Assets | `plugin.json` `"icon"` |
| --- | --- | --- | --- | --- | --- |
| Repo | `brand` | — | `BRAND` | `assets/icons/{light,dark}/brand.svg` | — |
| Default | `_default` | *(fallback)* | `PKG` | `assets/icons/{light,dark}/_default.svg` | `"archive"` |
| Shipped | `sample` | `rcarmo.sample` | `SEED` | `assets/icons/{light,dark}/sample.svg` | `"plug_connect"` |
| #1 | `scheduler` | `rcarmo.scheduler` | `CORE` | `assets/icons/{light,dark}/scheduler.svg` | `"calendar_month"` |
| #2 | `dream` | `rcarmo.dream` | `CORE` | `assets/icons/{light,dark}/dream.svg` | `"neurology"` |
| #3 | `goals` | `rcarmo.goals` | `CORE` | `assets/icons/{light,dark}/goals.svg` | `"task_alt"` |
| #24 | `plan` | `rcarmo.plan` | `CORE` | `assets/icons/{light,dark}/plan.svg` | `"view_agenda"` |
| #4 | `notify` | `rcarmo.notify` | `CORE` | `assets/icons/{light,dark}/notify.svg` | `"bolt"` |
| #5 | `usage` | `rcarmo.usage` | `OBS` | `assets/icons/{light,dark}/usage.svg` | `"monitoring"` |
| #159 | `github` | `rcarmo.github` | `OBS` | `assets/icons/{light,dark}/github.svg` | `"published_with_changes"` |
| Shipped | `subscriptions` | `rcarmo.subscriptions` | `OBS` | `assets/icons/{light,dark}/subscriptions.svg` | `"dock_to_right"` |
| #6 | `telemetry` | `rcarmo.telemetry` | `OBS` | `assets/icons/{light,dark}/telemetry.svg` | `"steps"` |
| #7 | `editor` | `rcarmo.editor` | `STUDIO` | `assets/icons/{light,dark}/editor.svg` | `"code"` |
| #8 | `office` | `rcarmo.office` | `STUDIO` | `assets/icons/{light,dark}/office.svg` | `"description"` |
| #9 | `drawio` | `rcarmo.drawio` | `STUDIO` | `assets/icons/{light,dark}/drawio.svg` | `"draw"` |
| #155 | `kanban` | `rcarmo.kanban` | `STUDIO` | `assets/icons/{light,dark}/kanban.svg` | `"view_column_2"` |
| #156 | `mindmap` | `rcarmo.mindmap` | `STUDIO` | `assets/icons/{light,dark}/mindmap.svg` | `"call_split"` |
| #10 | `images` | `rcarmo.images` | `STUDIO` | `assets/icons/{light,dark}/images.svg` | `"image"` |
| Shipped | `themes` | `rcarmo.themes` | `STUDIO` | `assets/icons/{light,dark}/themes.svg` | `"visibility"` |
| Shipped | `powertoys` | `rcarmo.powertoys` | `STUDIO` | `assets/icons/{light,dark}/powertoys.svg` | `"build"` |
| #67 | `viewer` | `rcarmo.viewer` | `STUDIO` | `assets/icons/{light,dark}/viewer.svg` | `"open_in_full"` |
| #70 | `webterm` | `rcarmo.webterm` | `STUDIO` | `assets/icons/{light,dark}/webterm.svg` | `"terminal"` |
| Shipped | `systemmap` | `rcarmo.systemmap` | `STUDIO` | `assets/icons/{light,dark}/systemmap.svg` | `"lan"` |
| #11 | `proxmox` | `rcarmo.proxmox` | `INFRA` | `assets/icons/{light,dark}/proxmox.svg` | `"computer"` |
| #12 | `portainer` | `rcarmo.portainer` | `INFRA` | `assets/icons/{light,dark}/portainer.svg` | `"layers"` |
| #13 | `restic` | `rcarmo.restic` | `INFRA` | `assets/icons/{light,dark}/restic.svg` | `"archive"` |
| #25 | `keepass` | `rcarmo.keepass` | `INFRA` | `assets/icons/{light,dark}/keepass.svg` | `"key"` |
| #14 | `browser` | `rcarmo.browser` | `INFRA` | `assets/icons/{light,dark}/browser.svg` | `"public"` |
| #15 | `telegram` | `rcarmo.telegram` | `BRIDGE` | `assets/icons/{light,dark}/telegram.svg` | `"forum"` |
| #16 | `mail` | `rcarmo.mail` | `BRIDGE` | `assets/icons/{light,dark}/mail.svg` | `"inbox"` |
| #17 | `astgrep` | `rcarmo.astgrep` | `DEV` | `assets/icons/{light,dark}/astgrep.svg` | `"search"` |
| #18 | `autoresearch` | `rcarmo.autoresearch` | `LAB` | `assets/icons/{light,dark}/autoresearch.svg` | `"auto_awesome"` |
