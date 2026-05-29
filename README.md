# Raw HTML Text Editor

**The simplest way to visually edit a raw `.html` file — built for the age of agent-generated pages.**

[Live demo](https://codevladdo.github.io/raw_html_text_editor/) · No install · No build step · No dependencies · One file.

---

AI agents now produce beautiful, self-contained HTML pages — landing pages, briefs, dashboards, one-pagers. But the moment you want to tweak a headline, nudge a color, or reorder a section, you're back in a code editor scrolling through hundreds of lines of markup (and the page's fade-in animations make it hard to even *see* what you're editing).

Raw HTML Text Editor fixes that. Drop in any `.html` file and edit it like a document: click to select, double-click to rewrite text, drag to rearrange, restyle in a side panel — then save the clean code straight back to the file.

> It's a single HTML file. Open it in your browser and you're editing. That's the whole tool.

## Why it exists

- **Made for agent output.** An "Edit-friendly view" reveals fade-in / scroll-reveal sections, freezes animations, and hides loaders and splash screens — so you can actually see and edit pages that were designed to animate in.
- **Round-trips clean HTML.** Your `<script>` tags are made inert while you edit and restored on export. Nothing runs inside the editor, and your code comes back intact — minus the editor's own UI.
- **No lock-in.** No framework, no account, no server, no telemetry, no network calls. Just a browser.

## Features

- **Open** via file picker or drag-and-drop
- **Click to select** any element; breadcrumb to walk up the tree
- **Double-click to edit text** inline
- **Inspector panel** — color, font size / weight / align / line-height / letter-spacing, background, padding, margin, width, radius, border, opacity, display; plus `class`, `id`, and `href` / `src` / `alt`
- **Drag to rearrange**, duplicate, delete, move up / down
- **Undo / redo** (up to 60 steps)
- **Live HTML source** drawer with copy-to-clipboard
- **Save back to the same file** (Chrome / Edge), or Save as / Download anywhere
- **Preview** the edited page with its scripts live, in a new tab

## Use it

**Option 1 — live demo:** open the [hosted version](https://codevladdo.github.io/raw_html_text_editor/).

**Option 2 — local:** download `index.html` and open it in your browser (just double-click it).

Then drag any `.html` file onto the window, or click **Open**.

> **Save-in-place** (overwriting the original file) uses the [File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API), available in **Chrome and Edge**. In Firefox and Safari the editor falls back to **Download** / **Save as** — everything else works the same.

## Keyboard shortcuts

| Action | Shortcut |
| --- | --- |
| Edit text | double-click / `Enter` |
| Duplicate | `Cmd/Ctrl + D` |
| Delete | `Delete` / `Backspace` |
| Move up / down | `Cmd/Ctrl + Up` / `Down` |
| Undo / redo | `Cmd/Ctrl + Z` / `Cmd/Ctrl + Shift + Z` |
| Deselect / exit text edit | `Esc` |

## How it works

The page you're editing is rendered inside a same-origin `<iframe srcdoc>`, so it looks pixel-identical to the original. On load, the editor parses your file and marks every `<script>` inert so nothing executes while you work. It then manipulates the iframe's live DOM from the parent document. On export it scrubs the editor's own markup, restores your scripts, and serializes clean HTML back out. Around 800 lines of vanilla JavaScript, no dependencies, no build.

## Roadmap / help wanted

This is intentionally small and early (v0) — and it would love contributors. A few directions:

- [ ] Insert **new** elements (text, image, section), not just edit existing ones
- [ ] Class autocomplete / utility-class–aware editing
- [ ] Multi-select and group operations
- [ ] Responsive preview widths (mobile / tablet / desktop)
- [ ] Font-family picker and richer typography controls
- [ ] Image upload, inlined as a data URI
- [ ] Find / replace across text

Have an idea or a fix? **Open an issue or a pull request** — see [CONTRIBUTING.md](CONTRIBUTING.md).

## Contributing

The whole app is one file: `index.html` (markup + styles + a single `<script>`). No build step, no dependencies. Edit it, open it in a browser, test. Pull requests are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) — free to use, modify, and build on.
