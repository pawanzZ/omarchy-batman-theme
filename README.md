# Omarchy Batman Theme

A dark [Omarchy](https://omarchy.org/) theme inspired by the iconic **Batman** palette — pitch-black Gotham surfaces, Bat-Signal yellow, cool steel gray, and cape/cowl blue — paired with 4 centered dark Batman wallpapers and a custom Bat-Signal screensaver.

![Batman Theme Preview](preview.png)

### Desktop & Dock

![Batman Theme Desktop and Dock](desktop-preview.png)

### Floating Apps (Folio, About, Battery & Terminal)

![Batman Theme Floating Apps](floating-preview.png)

### Apps Drawer (`Super + Alt + Space`)

![Batman Theme Apps Drawer](apps-preview.png)

## Install

```bash
omarchy theme install https://github.com/pawanzZ/omarchy-batman-theme.git
```

Or switch back later with:

```bash
omarchy theme set "Batman"
```

## Palette

| Role | Color |
| --- | --- |
| Background | `#0c0d11` |
| Darker Background | `#050507` |
| Lighter Background | `#181b22` |
| Selection | `#232e42` |
| Foreground | `#d8dce3` |
| Muted | `#5e687a` |
| Accent / Yellow | `#f2c900` |
| Blue | `#4a82d4` |
| Cyan | `#5ea3cc` |
| Red | `#cf5555` |
| Green | `#6fa388` |
| Orange | `#d99a26` |
| Magenta | `#828ec9` |

`foreground` on `background` contrast: **14.12:1**. `accent` on `background`: **12.14:1**. Every ANSI color passes **3:1+** contrast.

All app configs (Hyprland borders, terminals, `btop`, Neovim, VS Code, shell, keyboard backlight) are generated automatically by Omarchy from `colors.toml`.

## Wallpapers

Included in `backgrounds/`:

1. `1-batman-shadows.jpg` — 3839×2160 dark Batman centered in mist on pure black
2. `2-batman-minimal.jpg` — 3840×2160 pitch-black minimal Batman silhouette
3. `3-batman-cowl.jpg` — 3840×2160 dark charcoal backdrop with centered cowl
4. `4-batman-emblem.jpg` — 2560×1600 dark geometric backdrop with centered bat emblem

Cycle with `omarchy theme bg next`.

## Paired Screensaver

![Bat-Signal Screensaver Preview](screensaver-preview.png)

Preview it directly:

```bash
omarchy launch screensaver force --input ~/.config/omarchy/themes/batman/screensaver.txt \
  --include-effects spotlights,thunderstorm,smoke,swarm,rain,blackhole
```

To automatically swap your screensaver whenever you switch themes, back up your default and install a `theme-set` hook:

```bash
cp -n ~/.config/omarchy/branding/screensaver.txt ~/.config/omarchy/branding/screensaver.txt.default

cat <<'EOF' > /tmp/20-theme-screensaver
#!/bin/bash
set -euo pipefail
THEME_SLUG="${1:-}"
TARGET="$HOME/.config/omarchy/branding/screensaver.txt"
DEFAULT="$HOME/.config/omarchy/branding/screensaver.txt.default"
SRC="$HOME/.config/omarchy/themes/$THEME_SLUG/screensaver.txt"

if [[ -n "$THEME_SLUG" && -f "$SRC" ]]; then
  cp "$SRC" "$TARGET"
elif [[ -f "$DEFAULT" ]]; then
  cp "$DEFAULT" "$TARGET"
fi
EOF

omarchy hook install theme-set /tmp/20-theme-screensaver
```

## Repo Compatibility

This repository contains only safe static assets (`colors.toml`, `backgrounds/`, `screensaver.txt`, previews, and docs) — no `*.lua`, terminal configs, or `vscode.json` — so `omarchy theme install` keeps every file without dropping anything.

## Credits & Notice

- Wallpapers sourced from community uploads on [Wallhaven](https://wallhaven.cc/). Batman and related marks are property of DC Comics / Warner Bros. Discovery; if redistributing, ensure you respect original artists' and rights holders' terms.
- Theme configuration and Bat-Signal screensaver art are MIT-licensed.
