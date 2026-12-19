# Changelog

All notable changes to S1B Neon are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the theme uses [Semantic Versioning](https://semver.org/).

## [1.1.0] - 2026-12-19

### Changed

- Submenus (LIBRARY / STORE hover menus) now show the double neon border on all four sides. The right and bottom edges are no longer clipped, and the square X11 window corners no longer peek out behind the menu.
- The URL bar and the top menu items (View / Friends / Games / Help) use a subtle keycap border with a cyan neon hover, matching the STORE / LIBRARY / COMMUNITY tabs.
- The Downloads section dividers and the Friends list group dividers use the same magenta-to-cyan gradient as the context menu separators.
- Downloads view:
  - removed the inner border that cut across the game banner where the network graph starts
  - the floating hover card has a lilac neon border, a soft glow and a blurred backdrop
  - the download and remove buttons in SCHEDULED are separated by 6px, and the remove button has a dark background with a magenta border
  - the Settings gear in the top-right is a dark keycap with a neon hover

### Added

- Millennium metadata in `skin.json`: `github` repository link plus `header_image` and `splash_image`.

## [1.0.0] - 2026-11-18

### Added

- Initial release of S1B Neon, a cyberpunk glass-neon theme for Steam with Millennium, built on Material-Theme.

### Fixed

- 2026-12-06: kept the top navigation tabs clickable by removing the vertical offset on the tab keycaps.
