# VS Code Settings

Minimal black & white VS Code configuration. No distractions, no color noise — just code.

---

## Theme

**[Vercel Theme](https://marketplace.visualstudio.com/items?itemName=MohamedAchaq.vercel-theme)** by Mohamed Achaq

A minimal theme based on the Vercel website color palette. The original theme is used as a base, with all colors overridden to a strict black `#000000` and white `#ffffff` scheme via `workbench.colorCustomizations`.

---

## Font

**[JetBrains Mono](https://www.jetbrains.com/lp/mono/)** — size 15, ligatures enabled.

Download and install on Windows before using this config. Font ligatures transform `=>`, `===`, `!==`, `->`, `>=` into clean symbols.

---

## Extensions

| Extension | Purpose |
|-----------|---------|
| [Vercel Theme](https://marketplace.visualstudio.com/items?itemName=MohamedAchaq.vercel-theme) | Base color theme |
| [Apc Customize UI++](https://marketplace.visualstudio.com/items?itemName=drcika.apc-extension) | Deep UI customization via CSS injection — used to style the activity bar icons as monochromatic |

---

## What this config does

### Window & Layout
- Command center (top search bar) hidden — use `Ctrl+Shift+P` for commands, `Ctrl+P` for files
- Status bar hidden
- Layout control buttons hidden
- Activity bar moved to **top horizontal position** with monochromatic icons
- Compact menu bar (hamburger `≡`)
- Startup editor disabled — opens blank

### Editor
- Font: JetBrains Mono 15px with ligatures
- No minimap
- No indent guides
- No bracket pair guides
- No glyph margin (debug/error icons column)
- No rounded selection
- Thin scrollbars (4px)
- Overview ruler border hidden

### Color Scheme
Pure black `#000000` background across all areas with no visible borders or separators. Text is white `#ffffff`. Secondary text is `#aaaaaa`. Selection uses a dark gray `#404040` background so syntax colors remain readable. Hover and active selection invert to white background with black text.

---

## Installation

1. Install VS Code
2. Install **JetBrains Mono** font
3. Install extensions: **Vercel Theme** and **Apc Customize UI++**
4. Open `settings.json` in VS Code (`Ctrl+Shift+P` → `Open User Settings JSON`)
5. Replace the content with the `settings.json` from this repo
6. Restart VS Code

---

## File structure

```
vscode-settings/
└── settings.json   # Full VS Code user settings
```
