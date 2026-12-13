# Changelog

All notable changes to **SmallTweaks** will be documented in this file.

## [1.0.2] - 2026-12-13

### Documentation
- Clarified that SmallTweaks requires no additional modules. Health Estimate is mentioned only for protected Item Piles tokens.
- Matched the bundled README and changelog to the public documentation. No changes to module behavior.

## [1.0.1] - 2026-12-13

### Changed
- The README now explains installation, lists the tested Foundry and D&D 5e versions, and links to the issue tracker.
- The package manifest links to the project page, issue tracker, and public changelog.

## [1.0.0] - 2026-12-13

### Added
- Initial standalone release for Foundry VTT v14 with zero required dependencies.
- **Modern ApplicationV2 Configuration Dashboard** (`SmallTweaksConfig`) with category sidebar, live search filter, scope badges (`World (GM)` / `Personal`), live canvas preview for Region Opacity, and one-click Restore Defaults.
- **Smart Window Placement:** Actor sheet edge docking, automatic token centering in the remaining canvas area, and transient dialog edge positioning.
- **Region Opacity:** Clean 0%–100% opacity slider for Scene Regions, configurable GM visibility, and automatic full-opacity reveal when editing on the Regions layer.
- **Shared Area Placement Preview:** Real-time, zero-DB-write socket preview showing other players and the GM where a player is aiming a spell area (GM placements stay hidden by default).
- **Hide Duplicate Condition Icons:** Purely visual deduplication of repeated D&D 5e condition glyphs on tokens.
- **Player Combat Health Bar:** Lightweight PIXI HP and Temp HP bar beneath player-owned tokens during active combat.
- **Door Proximity:** Enforces configurable maximum distance (using scene grid units) before non-GM players can open doors.
- **Item Piles QoL:** Optional floating hover button (`OPEN` / `LOOT` / `SHOP` / custom), per-token GM label override in Token HUD, and inanimate pile protection (HP, Active Effects, and Combat Tracker). If Health Estimate is active, its indicator is hidden from players on protected loot tokens.
- Full **English (`en`)** and **Brazilian Portuguese (`pt-BR`)** localizations.

## [0.1.0] - 2026-12-10

Development version preceding the initial public release.
