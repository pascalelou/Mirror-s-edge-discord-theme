# Changelog

## 2.4.0 - Unreleased

### Glass Motion

- Added the **Glass Motion** CSS animation system with centralized `--me-motion-*` timing, geometry, and per-effect toggle variables (`--me-motion-enabled` master switch + 8 individual toggles).
- **Fluid Server Rail**: smooth hover (`1.05`) and press (`0.95`) `scale` transitions, border/color transitions, and directional red pill entrance without shifting neighboring icons.
- **Channel Marker**: animated vertical `scaleY()` deployment from top origin for selected server channels and DMs with smooth color/background transitions.
- **Runner Trace**: directional left-to-right `scaleX()` reveal on the existing red chat header accent bar (360ms).
- **Glass Reveal (menus)**: subtle 4px vertical fade reveal on context menus and dropdowns (`[role="menu"]`, `[role="listbox"]`) using individual `translate` to preserve Discord positioning; excludes user profiles and tooltips.
- **Settings Reveal**: subtle panel entrance and capped 4-group stagger (32ms steps) for Discord settings modals, server settings, and BetterDiscord settings (`.bd-settings-group`).
- **Dynamic Composer**: smooth 220ms `:focus-within` border, subtle red halo, and background transition on `[class*="chat_"] [class*="channelTextArea_"]`.
- **Reaction Bounce**: subtle `1 -> 1.15 -> 1` micro-bounce scoped to active interaction (`:hover` / `:focus-within`) on selected reactions so existing reactions do not replay on channel load.
- **Runner Signal**: single 700ms low-intensity red pulse on ephemeral unread indicators (`newMessagesBar_` and `isUnread_` divider badge); intentionally excludes historical `mentioned_` messages.
- Added `@media (prefers-reduced-motion: reduce)` support that disables Glass Motion animations while keeping colors, markers, and focus rings intact.

## 2.3.0 - Unreleased

- Moved settings subsection accents onto Discord's separate navigation track and removed the inset stripe from selected radio rows so neither overlaps text or controls.
- Mapped native input focus tokens to runner red and kept a single focus ring on composite dialog inputs.
- Limited the chat header surface/accent to headers with toolbars, preserving readable titles on the dark call stage.
- Mapped the current chat gradient/base surface tokens to the light palette, including the forum canvas.
- Recorded the Windows narrow-window, thread/forum, search, image viewer, voice and dialog checks, including outstanding visual regressions and untested variants.
- Improved offline member name contrast while keeping avatars subdued.
- Matched the emoji search field's native focus border to runner red.
- Replaced exact tooltip/account class hashes and inline switch color matching with component selectors and native checkbox state.
- Reworked the server rail as a light stone surface and replaced the Discord Home glyph with a white runner mark on a red tile.
- Matched server and toolbar tooltips to the light palette with dark text, a subtle border and a red wayfinding edge.
- Rebalanced channel and DM navigation to light architectural surfaces with red selection markers.
- Removed the account panel's inline gradient and profile video without changing profile popouts.
- Mapped current brand colors to the theme palette and improved muted channel legibility.
- Corrected the current settings sliders and quick switcher selection contrast in the live client.
- Added a live Discord debugging guide and a coverage matrix for future visual checks.
- Added styling for the user and server settings layout.
- Added coverage for current switches, sliders, checkboxes, radios, tabs and buttons.
- Added consistent styling for modals, quick switcher, menus, dropdowns, tooltips and autocomplete.
- Added baseline styling for user profiles, Friends/Home, search results and the member list.
- Preserved Discord's chat and sidebar structure while changing their visual surfaces.
- Corrected OFF switch tracks so disabled states are no longer red.
- Recolored selected radio controls from Discord blue to runner red.
- Kept custom user profile colors/banners intact while adding a themed frame and tab accent.
- Removed custom profile artwork from the lower-left account control row.
- Refined the server rail separators, utility buttons and status badges.
- Reworked server hover tooltips with a light panel and red accent edge.
- Recolored channel unread markers to runner red.
- Added direct styling for the current inline switch indicator states.

All notable changes to MirrorsEdge are documented here.

## 2.2.0 - 2026-09-26

### Public release preparation

- Prepared the theme for a standalone public GitHub repository.
- Added BetterDiscord `@website` and `@source` metadata.
- Documented installation and customization.
- Added project licensing and fan-project disclaimer.

### Theme

- City of Glass-inspired light architectural surfaces.
- Runner-red server / DM navigation composition.
- Dark structural server rail.
- Original embedded rooftop / wayfinding background motif.
- Styled mentions, reactions, unread dividers, message composer, menus, dialogs, and focus states.
