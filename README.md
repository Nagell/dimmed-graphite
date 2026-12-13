# Dimmed Graphite

A dark Orca theme for long sessions: soft contrast, crisp colors, no glare. I tried most of the dark themes out there and kept running into the same two things - colors so pale everything blends together, or a frame stitched together from three slightly different greys. So I made my own.

- **One frame color.** Top bar, bottom bar and both sidebars share a single graphite (`#141517`). Chat, editor and terminal share one step lighter (`#1b1c1f`).
- **Soft contrast.** Off-white text (`#eaecef`) on mid-dark grey, no pure black, no pure white.
- **Material code colors.** Purple keywords, green strings, blue functions, amber types, orange numbers, cyan operators. Plain names get a cool blue-white, so they stop looking like punctuation.
- **Amber accent** (`#FFCB6B`) on buttons, focus rings and inline code in chat.
- **Matching terminal theme**, optional.

Pairs well with [Python Rich Syntax](https://github.com/Nagell/python-rich-syntax): Orca's built-in Python highlighting can't tell a function from a variable, that plugin can, and this theme colors what it finds.

## Install

Find **Dimmed Graphite** under Settings → Plugins, or install from the repo:

```sh
orca plugin install https://github.com/Nagell/dimmed-graphite.git
```

Then pick it in Settings → Appearance, as both the dark app theme **and** the dark editor theme (two separate settings). Leave the left sidebar appearance on Default: "Tinted" ignores the theme's colors, and so does picking "Match Terminal" as the app theme.

## Develop

```sh
orca plugin validate .
orca plugin dev load .     # Orca reloads on file changes
orca plugin dev reload     # when it doesn't, e.g. a folder inside WSL loaded from Windows
```

Colors live in `themes/dark.json`, token reference in Orca's [plugin-theme-tokens.md](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-theme-tokens.md).

MIT licensed.
