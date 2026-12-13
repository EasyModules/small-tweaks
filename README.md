# SmallTweaks

Lightweight, standalone quality-of-life tweaks for **Foundry VTT v14**.

No additional modules are required.

## AI Disclosure

This module was developed with assistance from AI coding tools, including OpenAI Codex and Neon 4. That assistance included writing code, debugging, and drafting technical documentation. The maintainer directs development and is responsible for releases and ongoing maintenance.

## Installation

1. In Foundry's Setup screen, open **Add-on Modules → Install Module**.
2. Paste the [manifest URL](https://github.com/EasyModules/small-tweaks/releases/latest/download/module.json) into the **Manifest URL** field and click **Install**.
3. Launch your world and enable **SmallTweaks** under **Game Settings → Manage Modules**.

Previous versions and their files are available on the [Releases page](https://github.com/EasyModules/small-tweaks/releases).

---

## Features

### Interface & Windows
- **Smart Window Placement** *(Personal)*
  - Automatically docks opened Actor sheets to the left or right edge of the viewport.
  - Smoothly pans the camera so the actor's token stays centered in the remaining open canvas area.
  - Keeps transient dialogs and prompts cleanly positioned along your preferred screen edge.

### Canvas & Visuals
- **Region Opacity** *(World / GM)*
  - Makes Scene Regions translucent during normal play via a live **0%–100% slider** so spell animations and map artwork stay crisp and readable.
  - Supports separate GM visibility (*Same as Players*, *Subtle 25%*, or *Always Fully Visible*).
  - Automatically reveals Regions at full opacity when the GM selects the **Regions** tool on the left toolbar (and during active placement previews).
- **Shared Area Placement Preview** *(World / GM)*
  - Broadcasts a lightweight, throttled socket outline (`PIXI.Graphics` + player name) so the party and GM can see in real time where a player is aiming a spell area before clicking — zero database writes.
  - GM placements are private by default (optional toggle to share).
- **Hide Duplicate Condition Icons** *(World / GM)*
  - Visually deduplicates repeated D&D 5e condition icons on tokens when multiple Active Effects apply the same status, without modifying any Active Effects or game mechanics.
- **Player Combat Health Bar** *(Personal)*
  - Renders a compact, non-intrusive HP and Temp HP bar beneath player-owned tokens during active combat (players only; GMs are unaffected).

### Exploration & Item Piles
- **Door Proximity** *(World / GM)*
  - Prevents non-GM players from opening doors from across the map by requiring a controlled/owned token to be within a configurable distance (in scene grid units). GMs are always exempt.
- **Item Piles QoL** *(World / GM — activates automatically when `item-piles` is enabled)*
  - Displays a clean floating hover button (`OPEN` / `LOOT` / `SHOP` or custom text) beneath Item Pile tokens, respecting Item Piles' native interaction distance and container lock/open rules.
  - Includes a per-token GM label override button in the Token HUD.
  - Protects inanimate piles (regular piles, containers, vaults) from HP changes, Active Effects, and Combat Tracker entries. Merchants are unaffected.
  - If Health Estimate is active, this protection also hides its health indicator from players on protected loot tokens. The SmallTweaks combat health bar does not require Health Estimate.

---

## Configuration

Open the modern control panel from:

**Game Settings → Configure Settings → SmallTweaks → Open Settings**

Or via macro / console:

```js
game.smallTweaks.openConfiguration();
```

- **Search & Categories:** Filter tweaks instantly by name, description, or keyword.
- **Live Slider Preview:** Dragging the **Region Opacity** slider previews the change live on the canvas before saving.
- **World vs. Personal Scope:** Players can freely adjust their personal tweaks (*Smart Window Placement*, *Player Combat Health Bar*) while GM-only world settings appear clearly marked and read-only.

---

## Compatibility

- **Foundry VTT v14**, tested on build `14.368` with D&D 5e `6.1.1`.
- The combat health bar and condition-icon tweaks use D&D 5e data. Test any system-specific tweak with your game system before relying on it at the table.
- Available in English (`en`) and Brazilian Portuguese (`pt-BR`).

## Support and release notes

Use [GitHub Issues](https://github.com/EasyModules/small-tweaks/issues) to report problems. Include your Foundry build, game system and version, the affected tweak, and steps to reproduce it.

See the [changelog](CHANGELOG.md) for release notes.

---

## License

Small Tweaks is free to install and use, including in paid games and streams. Modification, resale, and redistribution of this distribution are not permitted without written authorization, except as permitted by law. See [LICENSE](LICENSE).
