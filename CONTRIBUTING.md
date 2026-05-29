# Contributing

Thanks for wanting to make this better. The entire app lives in a single file — `index.html` (HTML + CSS + one `<script>`). There is no build step and no dependencies.

## Dev loop

1. Edit `index.html`.
2. Open it in your browser (double-click it, or serve the folder with any static server if you prefer).
3. Drag a sample `.html` file in and test your change.

A small test hook is exposed on `window.__ed` (for example `__ed.loadString`, `__ed.exportHTML`, `__ed.select`, `__ed.idoc`) so you can drive the editor from the console or an automated check.

## Guidelines

- **Keep it single-file and dependency-free.** That is the whole point of the project.
- **Match the existing vanilla-JS style** — no frameworks, no bundlers, no build tooling.
- **One focused change per pull request.** Describe what it does and how you tested it.
- **For larger features, open an issue first** so we can align on the approach before you build.

## Good first issues

See the Roadmap in the [README](README.md#roadmap--help-wanted). Inserting new elements, responsive preview widths, and a font-family picker are all great places to start.

## Reporting bugs

Open an issue with the steps to reproduce, what you expected, what happened, and your browser/version. If you can, attach the `.html` file (or a minimal snippet) that triggers it.
