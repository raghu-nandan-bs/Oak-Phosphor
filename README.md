# Oak Phosphor

A warm, retro-terminal theme for [Obsidian](https://obsidian.md): very dark beige and oak-brown surfaces, creamy paper-colored text and amber phosphor accents, like an old CRT monitor.

![Retro Terminal screenshot](screenshot.png)

## Features

- Dark, low-glare palette built from dark beige and oak brown
- Amber "phosphor" glow on headings
- Uppercase, letter-spaced headings with an oak underline on H1
- Monospace text font for the terminal feel (optional, easy to remove)
- Full set of syntax-highlight colors for code blocks
- Callouts, tags, links, blockquotes and lists all styled from one palette
- Light mode variant: the same oak and amber, printed on aged parchment
- Optional CRT scanline overlay

## Installation

### From the community directory

1. Open **Settings → Appearance**.
2. Under **Themes**, click **Manage**.
3. Search for **Retro Terminal** and click **Install and use**.

### Manual

1. Download `theme.css` and `manifest.json` from the [latest release](../../releases/latest).
2. Put them in `<your-vault>/.obsidian/themes/Retro Terminal/`.
3. In **Settings → Appearance**, select **Retro Terminal** as the theme.

## Customization

All colors live in one place, at the top of `theme.css`, inside `:root`:

| Variable | Default | Use |
| --- | --- | --- |
| `--crt-bg0` | `#15110b` | Darkest surfaces (sidebar edges, code blocks) |
| `--crt-bg1` | `#1c1810` | Secondary background |
| `--crt-bg` | `#221d14` | Main background |
| `--crt-bg3` | `#372f22` | Buttons and hover surfaces |
| `--crt-bg4` | `#4d4435` | Borders |
| `--crt-oak` | `#8b5e34` | Accent color, H1 underline |
| `--crt-fg` | `#d8c9a3` | Main text |
| `--crt-grey1` | `#a89a78` | Muted text |
| `--crt-amber` | `#e0a84f` | Links, tags, highlights |
| `--crt-amber-hi` | `#f0c070` | Hover and bold text |

Change a value there and the whole theme follows. Want green phosphor instead of amber? Swap the `--crt-amber` values for a green.

### Light mode

When Obsidian is in light mode, the `.theme-light` block (section 2b of `theme.css`) swaps in a parchment palette. Only the palette changes, so every element keeps the same styling as dark mode:

| Variable | Light value | Use |
| --- | --- | --- |
| `--crt-bg` | `#f3ead5` | Main background (parchment) |
| `--crt-bg1` | `#e8dcc0` | Secondary background |
| `--crt-bg0` | `#e0d2b2` | Recessed surfaces (code blocks, ribbon) |
| `--crt-bg3` | `#d8c6a0` | Buttons and active items |
| `--crt-bg4` | `#bfa87e` | Borders |
| `--crt-fg` | `#3a2c1a` | Main text (oak ink) |
| `--crt-amber` | `#9a5b12` | Links, tags, highlights (burnt amber) |
| `--crt-amber-hi` | `#7d4508` | Hover and bold text |

Accent colours are darkened so text on the main background stays at roughly WCAG AA contrast (4.5:1).

### Font

The theme uses **IBM Plex Mono** for note text and falls back to Courier New if it is not installed. To use your normal font, delete the two `--font-text-theme` and `--font-monospace-theme` lines in `theme.css`.

### CRT scanlines

At the bottom of `theme.css` there is a commented-out `body::after` block. Uncomment it to enable subtle scanlines over the whole app.

## Feedback

Found a bug or an element that looks wrong? Please [open an issue](../../issues) and include a screenshot and the plugins you use.

## License

See the [LICENSE](LICENSE) file.

---

Made by [Helder Maneco](https://github.com/Helder-Maneco).
