# Omarchy Mondrian Theme

> *Warm gesso canvas, bold lampblack grid lines, and purposeful primary pigments — an authentic De Stijl / Neo-Plasticism light theme for [Omarchy](https://omarchy.org).*

![Mondrian Theme Preview](preview.png)

## Design Philosophy

Inspired by Piet Mondrian's Neo-Plasticist compositions of the 1920s and 1930s, this theme translates De Stijl principles directly into a calm, legible everyday desktop:

- **Warm Gallery Ground (`#f4f1ea`)** — Soft gesso off-white with structured canvas-gray surface steps (`#e9e5dc`, `#dcd7cc`, `#e6e2d8`) that stay comfortable during long coding sessions.
- **Lampblack Structure (`#111111`)** — Crisp 16.7:1 body text contrast and authoritative 3px black grid frames across windows, popups, menus, launcher, and dialogs.
- **Purposeful Primary Triad** — Each De Stijl primary carries a clear semantic role across the shell and terminal:
  - **Cobalt Blue (`#134b8a`)** — Accent, selection, keyboard focus, active lock input, and 4px left-edge selection bars.
  - **Vermilion Red (`#c82219`)** — Bar alerts, urgent states, and error borders.
  - **Cadmium Ochre / Yellow (`#a37000` / `#d49b00`)** — Warnings and notification countdown progress bars.

---

## Installation

Install directly with the Omarchy CLI:

```bash
omarchy theme install https://github.com/philippe-nougaillon/omarchy-mondrian-theme.git
```

Cycle through the three included wallpapers anytime with:

```bash
omarchy theme bg next
```

---

## Screenshots & Wallpapers

### Live Desktop — `cliamp` & Console

`cliamp` running side-by-side next to an open `foot` terminal with `fastfetch`, showing the bold 3px lampblack active border, 0px orthogonal corners, and warm gesso surface over the gallery wallpaper:

![cliamp and Console on Mondrian](screenshots/desktop-cliamp-console.png)

### De Stijl `btop` & Omarchy Menu

| Four-Pane Primary `btop` (`btop.theme`) | Omarchy Menu (`shell.toml`) |
| :---: | :---: |
| ![De Stijl btop](screenshots/desktop-btop.png) | ![Omarchy Menu](screenshots/desktop-menu.png) |

### Included Wallpapers

Three curated high-resolution compositions ship in [`backgrounds/`](backgrounds/):

![Included Mondrian Wallpapers](screenshots/wallpapers.jpg)

1. **`1-composition-gallery.webp`** (`2560×1600`) — Default desktop canvas with a calm open cream center and primary color blocks framing the perimeter.
2. **`2-composition-primary.webp`** (`2560×1600`) — Statement De Stijl composition anchored by a bold vermilion square and balanced primary planes.
3. **`3-composition-a-oil-canvas.webp`** (`3840×1646`) — High-resolution museum scan of Piet Mondrian's *Grande Composizione A* (1919–1920, Public Domain) with authentic oil brushwork and craquelure.

### Additional Desktop Previews

| Primary Statement (`2-composition-primary.webp`) | Museum Oil Canvas (`3-composition-a-oil-canvas.webp`) |
| :---: | :---: |
| ![Primary Composition Preview](screenshots/preview-primary.png) | ![Oil Canvas Composition Preview](screenshots/preview-oil-canvas.png) |

---

## What's Included

- **[`colors.toml`](colors.toml)** — Complete light-mode palette used by Omarchy to generate matching themes for Foot, Alacritty, Kitty, Ghostty, Neovim, VS Code, Helix, Chromium, Obsidian, Qt, keyboard backlight, and Hyprland window borders.
- **[`shell.toml`](shell.toml)** — Authentic De Stijl Omarchy shell styling: opaque warm-canvas bar, 3px lampblack frames on popups/notifications/menus/launcher/polkit/lock screen, 4px cobalt left-stripe row selection, vermilion alerts, and cadmium yellow notification countdowns.
- **[`btop.theme`](btop.theme)** — Four-pane De Stijl `btop` layout framing CPU (red), Memory (ochre yellow), Network (cobalt blue), and Processes (lampblack) with solid black grid dividers.
- **[`backgrounds/`](backgrounds/)** — Three high-resolution wallpapers (`2560×1600` and `3840×1646`).

---

## Color Palette

| Role | Hex | Contrast on `#f4f1ea` | Usage |
| :--- | :--- | :---: | :--- |
| **Canvas (`background`)** | `#f4f1ea` | — | Primary surface, bar, cards |
| **Canvas Gray (`dark_background`)** | `#e9e5dc` | — | Secondary surfaces |
| **Deep Gray (`darker_background`)** | `#dcd7cc` | — | Recessed meters & chrome |
| **Lampblack (`foreground`)** | `#111111` | 16.7:1 | Body ink & 3px grid borders |
| **Secondary Ink (`light_foreground`)** | `#363532` | 10.9:1 | Subheadings & metadata |
| **Subdued Ink (`dark_foreground`)** | `#68665f` | 5.1:1 | Comments & placeholders |
| **Cobalt Blue (`accent` / `blue`)** | `#134b8a` | 7.8:1 | Primary accent, links, selection bars |
| **Selection Wash (`selection`)** | `#d6e2f0` | — | Text & row selection tint |
| **Vermilion Red (`red`)** | `#c82219` | 5.0:1 | Errors, alerts, active bar indicator |
| **Cadmium Ochre (`yellow`)** | `#a37000` | 3.8:1 | Warnings (countdown uses `#d49b00`) |
| **Viridian (`green`)** | `#236b3c` | 5.8:1 | Diffs & success states |
| **Prussian Teal (`cyan`)** | `#166878` | 5.7:1 | Info & secondary syntax |
| **Alizarin (`magenta`)** | `#8f2454` | 7.3:1 | Keywords & special tokens |

---

## Optional: Authentic De Stijl Hyprland Geometry

For security, `omarchy theme install` intentionally skips executable `.lua` files from git repositories and regenerates Hyprland border colors from `colors.toml`.

To add Mondrian's full orthogonal geometry — **3px bold borders**, **strict 0px right angles**, **shadowless flat planes**, and **De Stijl window group tabs** — add the following to `~/.config/hypr/looknfeel.lua`:

```lua
-- Authentic De Stijl Hyprland geometry for Mondrian
hl.config({
  general = {
    gaps_in = 6,
    gaps_out = 10,
    border_size = 3,
  },

  decoration = {
    rounding = 0,
    shadow = { enabled = false },
    blur = { enabled = false },
  },

  group = {
    col = {
      border_active = "rgb(134b8a)",
      border_inactive = "rgba(1111114d)",
    },
    groupbar = {
      indicator_height = 3,
      text_color = "rgb(f4f1ea)",
      text_color_inactive = "rgb(363532)",
      col = {
        active = "rgb(111111)",
        inactive = "rgb(e5e1d8)",
      },
      gradients = false,
      gradient_rounding = 0,
    },
  },
})
```

---

## License & Credits

- Theme configuration and documentation are released under the [MIT License](LICENSE).
- `3-composition-a-oil-canvas.webp` features Piet Mondrian's *Grande Composizione A* (1919–1920), which is in the Public Domain.
