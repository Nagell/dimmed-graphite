<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![MIT License][license-shield]][license-url]
[![LinkedIn][linkedin-shield]][linkedin-url]

<!-- PROJECT HEADER -->
<br />
<div align="center">
  <h3 align="center">Dimmed Graphite</h3>

  <p align="center">
    A soft-contrast dark theme for Orca
    <br />
    <br />
    <a href="https://github.com/Nagell/dimmed-graphite/issues/new?labels=bug">Report Bug</a>
    ·
    <a href="https://github.com/Nagell/dimmed-graphite/issues/new?labels=enhancement">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#palette">Palette</a></li>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#development">Development</a></li>
      </ul>
    </li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

![Cover](images/cover.jpg)

A dark theme for [Orca](https://github.com/stablyai/orca) meant for long sessions: crisp colors, soft contrast and no glare. Comes with a matching light variant, Dimmed Graphite Light.

Most dark themes I tried ended up in one of two places - colors so pale that everything blends together, or a window frame stitched together from three slightly different greys that never quite match Orca's current layout. This one keeps it simple:

- **One frame color.** Top bar, bottom bar and both sidebars share a single graphite. Chat, editor and terminal share one step lighter.
- **Soft contrast.** Off-white text on mid-dark grey, no pure black and no pure white.
- **Material code colors**, mapped onto the token kinds Orca actually supports, so every rule in the theme takes effect.
- **Amber accent** on buttons and focus rings, a lemon yellow for inline code in chat.
- **Matching terminal theme**, optional.
- **Light variant.** One soft grey for frame, chat, editor and terminal (Orca paints the chat with the frame color in light mode, so flat is the only way to keep them equal), raised cards for chat bubbles and code, and the same code colors darkened for a light background.

Pairs well with [Python Rich Syntax](https://github.com/Nagell/python-rich-syntax): Orca's built-in Python highlighting can't tell a function from a variable, that plugin can, and this theme colors what it finds.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Palette

| Role | Color |
| --- | --- |
| Frame (bars, sidebars, tab strip) | `#101114` |
| Panels (chat, editor, terminal) | `#1b1c1f` |
| Text | `#eaecef` |
| Accent | `#ffcb6b` |
| Inline code in chat | `#d9bc33` |
| Keywords / strings / functions | `#c792ea` / `#c3e88d` / `#82aaff` |
| Types / numbers / operators | `#ffcb6b` / `#f78c6c` / `#89ddff` |
| Comments | `#727a82`, italic |

Dimmed Graphite Light:

| Role | Color |
| --- | --- |
| Frame, chat, editor and terminal | `#e9eaed` |
| Menus and dialogs | `#eeeff1` |
| Selected (active tab, hover) | `#e0e1e4` |
| Text | `#26282d` |
| Accent | `#8a5e00` |
| Inline code in chat | `#725e00` |
| Keywords / strings / functions | `#7446d6` / `#4f7d1c` / `#3a5fae` |
| Types / numbers / operators | `#9a7000` / `#c94f1a` / `#1a7d88` |
| Comments | `#767d85`, italic |

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

- [Orca plugin API](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-themes.md) (app theme, terminal theme)
- [Material Theme](https://github.com/material-theme/vsc-material-theme) palette for code colors

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

- [Orca](https://github.com/stablyai/orca) 1.4.246 or newer

### Installation

1. Find **Dimmed Graphite** under Settings → Plugins, or install it from the repository:

   ```sh
   orca plugin install https://github.com/Nagell/dimmed-graphite.git
   ```

   On Windows with WSL, run it with the Windows `orca.exe`; Orca's CLI inside WSL can't install plugins.

2. In Settings → Appearance, pick Dimmed Graphite as the dark app theme **and** as the dark editor theme. They are two separate settings; with only the app theme, files keep Orca's default editor colors. For light mode, pick Dimmed Graphite Light in the light slots the same way.
3. Optionally pick Dimmed Graphite (and Dimmed Graphite Light) as the terminal theme.
4. Leave the left sidebar appearance on Default. "Tinted" ignores the theme's colors, and so does choosing "Match Terminal" as the app theme.

### Development

```sh
orca plugin validate .
orca plugin dev load .     # Orca reloads on file changes
orca plugin dev reload     # when it doesn't, e.g. a WSL folder loaded from Windows
```

The colors live in `themes/dark.json`. Orca's [theme token reference](https://github.com/stablyai/orca/blob/main/docs/reference/plugin-theme-tokens.md) lists every token, and Orca drops any text color that fails its contrast check, so run `orca plugin validate` after each change.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

Dawid Nitka - [LinkedIn][linkedin-url]

Project Link: [https://github.com/Nagell/dimmed-graphite](https://github.com/Nagell/dimmed-graphite)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

- [Orca](https://github.com/stablyai/orca)
- [Material Theme](https://github.com/material-theme/vsc-material-theme)
- [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[license-shield]: https://img.shields.io/badge/License-MIT-lightgrey.svg?style=for-the-badge
[license-url]: ./LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://www.linkedin.com/in/dawidnitka
