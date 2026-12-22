# Mirror's Edge Discord Theme

**A City of Glass-inspired theme for BetterDiscord, Vencord and Equicord**

A fan-made Mirror's Edge-inspired Discord theme built around the visual language of the City of Glass: bright architectural surfaces, runner red accents, dark structural rails, and crisp wayfinding details.

> Independent fan project. Not affiliated with, endorsed by, or associated with Electronic Arts (EA), DICE, Discord, or BetterDiscord. Mirror's Edge and related names are trademarks of their respective owners.

## Features

- City of Glass-inspired white / stone interface
- Runner-red navigation markers, selections and action accents
- Light stone server rail with a red Mirror's Edge-inspired Home mark
- Custom channel, DM, mention, unread, reaction, composer, menu, and focus states
- Original embedded architectural SVG background
- **Glass Motion**: 8 minimalist, GPU-friendly CSS animations with per-effect toggles and `prefers-reduced-motion` support
- No external images, fonts, imports, or network requests
- Theme variables grouped at the top for quick customization

## Installation

### BetterDiscord

1. Download [`MirrorsEdge.theme.css`](./MirrorsEdge.theme.css).
2. Open Discord → **User Settings** → **Themes**.
3. Click **Open Themes Folder**.
4. Copy `MirrorsEdge.theme.css` into that folder.
5. Return to Discord and enable **Mirror's Edge - City of Glass**.

BetterDiscord theme folders are typically:

- **Windows:** `%appdata%\\BetterDiscord\\themes`
- **macOS:** `~/Library/Application Support/BetterDiscord/themes`
- **Linux:** `~/.config/BetterDiscord/themes`

## Customization

Edit these variables near the top of `MirrorsEdge.theme.css`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `--me-red` | `#d00b2e` | Main runner-red accent |
| `--me-red-deep` | `#a70726` | Darker red for emphasis / hover states |
| `--me-ink` | `#20272d` | Main dark structural color |
| `--me-paper` | `#fff` | Main surface color |
| `--me-stone` | `#edf1f2` | Secondary architectural surface |
| `--me-line` | `#d7dde0` | Borders and dividers |
| `--me-muted` | `#59666f` | Muted text |
| `--me-rail` | `rgba(247, 249, 249, .94)` | Server navigation rail |
| `--me-tooltip` | `#fbfcfc` | Tooltip surface |

### Glass Motion

Glass Motion adds eight subtle, Mirror's Edge-inspired CSS animations (Fluid Server Rail, Channel Marker, Runner Trace, Glass Reveal for menus, Settings Reveal, Dynamic Composer, Reaction Bounce, and Runner Signal). All parameters are centralized under `--me-motion-*` variables near the bottom of `MirrorsEdge.theme.css`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `--me-motion-enabled` | `1` | Master switch (`0` disables all Glass Motion animations globally) |
| `--me-motion-server-rail` | `1` | Fluid Server Rail hover/press scale and active pill animation |
| `--me-motion-channel-marker` | `1` | Channel and DM red selection bar (`scaleY`) and color transitions |
| `--me-motion-runner-trace` | `1` | Chat header red accent horizontal trace (`scaleX`) |
| `--me-motion-glass-reveal` | `1` | Context menu and dropdown fade + 4px reveal (excludes profiles and tooltips) |
| `--me-motion-settings-reveal` | `1` | Discord and BetterDiscord settings panel reveal with subtle stagger |
| `--me-motion-dynamic-composer` | `1` | Smooth composer focus border, halo, and background transition |
| `--me-motion-reaction-bounce` | `1` | Micro-bounce feedback when adding/interacting with reactions |
| `--me-motion-runner-signal` | `1` | Single low-intensity red pulse on new message bars and unread dividers |
| `--me-motion-fast` / `normal` / `slow` / `signal` | `120ms` / `220ms` / `360ms` / `700ms` | Animation durations |
| `--me-motion-easing` | `cubic-bezier(0.16, 1, 0.3, 1)` | Primary architectural easing curve |

To disable Glass Motion globally (for example in BetterDiscord Custom CSS), add:

```css
:root { --me-motion-enabled: 0; }
```

Glass Motion automatically disables motion when the system or client enables `prefers-reduced-motion: reduce`, while preserving all colors, selection markers, and keyboard focus indicators.

## Updating

Replace your local `MirrorsEdge.theme.css` with the newest version from this repository.

The BetterDiscord listing, once approved, will also track updates committed to this repository.

## Compatibility

Discord changes its generated class names and UI structure regularly. The [development guide](./DEVELOPMENT.md) explains how to inspect a regression, and the [coverage matrix](./tests/COVERAGE.md) records what has been checked. If an update breaks part of the theme, please open an issue with:

- the affected screen or component;
- a screenshot;
- your Discord channel (Stable / PTB / Canary if relevant);
- the Mirror's Edge - City of Glass theme version.

## License

The source code in this repository is released under the [MIT License](./LICENSE).

The license applies to this project's original code only. Third-party trademarks and product names remain the property of their respective owners.
