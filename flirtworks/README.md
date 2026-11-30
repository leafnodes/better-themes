# FlirtWorks Galaxy: Discord Theme for Vencord & BetterDiscord

A lightweight **deep-space galaxy Discord theme** with a built-in **visual settings page**. Works with **Vencord**, **BetterDiscord**, and any client that supports custom CSS. No blur, no animations, no heavy effects, so it stays easy on RAM and GPU.

![License](https://img.shields.io/badge/license-MIT-8b5cf6)
![Vencord](https://img.shields.io/badge/Vencord-compatible-5a3cb0)
![BetterDiscord](https://img.shields.io/badge/BetterDiscord-compatible-a8286a)
![Lightweight](https://img.shields.io/badge/performance-lightweight-1d9bb5)

<!-- Add screenshots to /screenshots and uncomment:
![Preview](screenshots/preview.png)
-->

## Features

- Dark galaxy palette: deep navy backgrounds with muted violet, magenta and cyan accents
- **Settings page** (`flirtworks-theme-settings.html`) with a live preview: change fonts, colors, glow, roundness and more, then download your own version
- Futuristic fonts by default (Orbitron + Exo 2), fully swappable
- Every setting is a CSS variable in a labeled `CONFIG` block at the top of the file
- Static gradients only, with no `backdrop-filter` or animations
- Covers server list, channels, chat, message box, buttons, badges, member list and scrollbars

## Install

### Vencord
1. Download `flirtworks.theme.css`.
2. In Discord: **Settings → Vencord → Themes → Open Themes Folder**, and drop the file in.
3. Enable **FlirtWorks Galaxy** in the Themes tab.

Or use **Online Themes** and paste the raw file URL:
```
https://raw.githubusercontent.com/YOUR_USERNAME/flirtworks-galaxy-discord-theme/main/flirtworks.theme.css
```
Or paste the whole file into **Vencord → QuickCSS**.

### BetterDiscord
1. Download `flirtworks.theme.css`.
2. **Settings → Themes → Open Themes Folder**, and drop the file in.
3. Enable **FlirtWorks Galaxy**.

## Customize

**Easy way:** open `flirtworks-theme-settings.html` in your browser, adjust the options, and click **Download .theme.css**.

**Manual way:** edit the values in the `CONFIG` block at the top of `flirtworks.theme.css`:

| Setting | What it changes |
|---|---|
| `--fw-font-head / body / mono` | Heading, body and code fonts |
| `--fw-weight`, `--fw-head-weight` | Font weights |
| `--fw-space-0` to `--fw-space-3` | Background layers (darkest to lightest) |
| `--fw-violet`, `--fw-pink`, `--fw-cyan` | Accent colors |
| `--fw-link`, `--fw-badge`, `--fw-select` | Links, notification badges, active channel bar |
| `--fw-btn-from/to`, `--fw-pill-from/to` | Button and server-pill gradients |
| `--fw-glow` | Strength of the background glow (0 turns it off) |
| `--fw-radius`, `--fw-border` | Corner roundness and border visibility |

To avoid loading web fonts, delete the `@import` line at the top and set a font you already have installed.

## Troubleshooting

- **A part of the UI isn't styled:** Discord renames internal CSS classes now and then. Please [open an issue](../../issues) with a screenshot.
- **Fonts don't change:** check that the font name is spelled exactly, or that the `@import` line is still present.
- **Colors look off in light mode:** this theme is designed for dark mode.

## Contributing

Issues and pull requests are welcome. Keep it lightweight: no blur or animated effects by default.

## Disclaimer

Custom client mods and themes aren't officially supported by Discord. Use at your own discretion. This project is not affiliated with Discord, Vencord or BetterDiscord.

## License

[MIT](LICENSE)
