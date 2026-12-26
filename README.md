# koko-mona-theme

**English** | [日本語](README.ja.md)

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![For: Markdown Preview Enhanced](https://img.shields.io/badge/for-Markdown%20Preview%20Enhanced-0969da.svg)](https://shd101wyy.github.io/markdown-preview-enhanced/)

A drop-in GitHub & [QLMarkdown](https://github.com/sbarex/QLMarkdown)-inspired theme for VS Code's **Markdown Preview Enhanced (MPE)**.

Named as a play on GitHub's Octocat, **Mona**, and the Japanese phrase ***"koko mo na"*** (ここもな — roughly *"here too"* / *"this one too"*), meaning your Markdown looks like GitHub here as well.

## Why `koko-mona`?

- **One file, Light & Dark** — Follows your VS Code theme inside the editor (`body.vscode-dark` / `body.vscode-high-contrast`), and automatically falls back to your OS `prefers-color-scheme` in standalone HTML exports.
- **True GitHub Alerts** — Restyles MPE's `.callout[data-callout=...]` output with transparent backgrounds, crisp left borders, and official Octicons SVG icons.
- **GitHub Primer & PrettyLights colors** — Includes built-in Prism.js syntax highlighting for both Light and Dark modes, plus accurate `diff` added/deleted colors.
- **Clean exports** — Tuned for responsive preview resizing, HTML export, PDF printing, and PNG/JPEG export.
- **Effortless scaling** — Change a single `font-size` line and the entire document scales proportionally via `em` units.

## Quick Start

1. Open the Command Palette in VS Code (`Cmd + Shift + P` / `Ctrl + Shift + P`).
2. Run **`Markdown Preview Enhanced: Customize CSS (Global)`**.
   - macOS / Linux (recent versions): `~/.local/state/crossnote/style.less`
   - Older versions: `~/.mume/style.less`
3. Copy the contents of [`style.less`](style.less) into that file and save.
4. Refresh or reopen the MPE preview pane.

## Recommended Settings

Add the following to your VS Code `settings.json` to avoid conflicts with built-in preview themes:

```json
{
  "markdown-preview-enhanced.previewTheme": "none.css",
  "markdown-preview-enhanced.codeBlockTheme": "auto.css"
}
```

### Optional Tweaks

- **Line breaks**: Set `"markdown-preview-enhanced.breakOnSingleNewLine": false` to match GitHub/QLMarkdown behavior (single line breaks will not render as `<br>`).

## Customization

### Adjust Global Scale

Edit `font-size` in `.markdown-preview.markdown-preview` inside `style.less`. Headings, blockquotes, horizontal rules, inline code, and `kbd` elements scale together:

```less
.markdown-preview.markdown-preview {
  font-size: 14px; // e.g. 13px, 15px, 16px
}
```

## Known Limitations

- **Syntax highlighting granularity**: MPE uses **Prism.js** (regex-based), whereas GitHub uses **PrettyLights** (TextMate-based). Even though colors match GitHub's official palette, some tokens (e.g. TypeScript template interpolations, types, or certain operators) may be highlighted differently due to tokenizer differences.

## Changes from Upstream

Derived from `default.css` in [`sbarex/QLMarkdown`](https://github.com/sbarex/QLMarkdown) (last updated `2026-12-27`):

- Adapted selectors from `.markdown-body` / `article` to MPE's `.markdown-preview.markdown-preview`.
- Switched dark mode detection to prioritize VS Code/MPE theme classes (`body.vscode-dark`, `body.vscode-high-contrast`, `body[data-preview-theme="dark"]`) with `:root:has(...)` + `prefers-color-scheme` fallback outside VS Code.
- Updated Light and Dark palettes to match GitHub Primer.
- Restyled MPE's `.callout[data-callout=...]` alerts with Octicons SVG icons and GitHub colors.
- Added Prism.js syntax highlighting rules using GitHub PrettyLights colors and accurate `diff` styles.
- Reset `blockquote` backgrounds/borders/padding and fixed text colors for inline `code`, `kbd`, `mark`, `strong`/`b`, `th`/`td`, and `dt`.
- Scaled base typography to `14px` using `em` units.
- Fixed responsive frame spacing (`6px` radius, matching inner/outer background above `902px`), HTML export centering, and the top white margin-collapse gap.
- Added table wrapping rules and `@media print` styles (forced Light theme, color preservation, `pre` wrapping, repeating `thead`, and page-break guards).

## Credits & License

- **Base stylesheet**: `default.css` from [QLMarkdown (`sbarex/QLMarkdown`)](https://github.com/sbarex/QLMarkdown)
  - Copyright (c) sbarex
- **Modifications**:
  - Copyright (c) 2026 k3iJay ([@k3ijay](https://github.com/k3ijay))
- **License**: **GNU General Public License v3.0 (GPL-3.0)** — see [LICENSE](LICENSE) for full terms.

This project is distributed as a derivative work of `sbarex/QLMarkdown` under the GPL-3.0, without any warranty.
