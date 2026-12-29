# ElvUI Consume Planner

A native ElvUI plugin for planning, tracking, buying, and using raid consumables in World of Warcraft: Forever.

Includes all features from **Consume Planner** (based on the Arc Auras Consume module) with full ElvUI theme synchronization, `/elvui` options, a `Consumes` DataText, and DataBar glow alerts.

## Features
- **All Core Consume Planner Features**:
  - Class/spec templates, auto spec detection, custom lists, tag grouping, and buff/cooldown clash detection.
  - Bag, bank, mail, and alt counting (including weapon oil charges and equivalent items).
  - One-click bank **Take / Deposit** (splits stacks, pulls partly used charges first) with a Blizzard bank tab or floating bar for ElvUI Bags / bag addons.
  - **Buy Consumes** AH tab (skinned with ElvUI) with price caps, **Buy next** queue, and optional Auctionator multi-search & live prices.
  - Movable **Raid Night** and **Stock** on-screen trackers with live buff/weapon-oil tracking, optional **click-to-use** (right-click for off-hand oils), combat lockdown safety, and 7 load conditions.
  - Optional raid/group join prompt (deferred in combat) and `ACS1:` list import/export.
  - Four checklist views: Table, Progress rows, Grouped, and Icon grid.
- **Native ElvUI Theme Matching**:
  - Dynamically pulls your ElvUI backdrop transparency, background/border colors, Value Color (including Class Color), font, statusbar texture, and icon crop (`E.TexCoords`).
  - Automatically updates live when you switch, copy, reset, or edit your ElvUI profile.
- **ElvUI Options Integration**:
  - Full settings panel under `/elvui` → **Consume Planner** for theme toggles, AH/bank/ready-list integration, raid prompt mode, both tracker boxes, and DataBar alerts.
- **`Consumes` DataText**:
  - Shows live bag readiness for your active list (e.g., `Consumes: 8/10`) with a detailed hover tooltip.
  - **Left Click**: Toggle the Raid Night on-screen tracker box.
  - **Right Click**: Toggle the Consume Planner window.
- **DataBar Alerts** *(optional toggles under `/elvui` → Consume Planner → DataBar Alerts)*:
  - **Whisper Messenger**: Pulses your `Whisper Messenger` DataText slot in yellow with the unread count (`Whisper Messenger (N)`) and optionally hides the floating widget icon (and/or minimap icon).
  - **Mail**: Pulses ElvUI's `Mail` DataText slot in yellow when you have new mail.
  - Customizable glow color and a **Preview Glow (5s)** button.

## Slash Commands
- `/ecp`, `/consumes`, or `/consumeplanner` — Toggle the planner window
- `/ecp config` — Open `/elvui` → Consume Planner options
- `/ecp raid`, `/ecp stock`, `/ecp lists`, `/ecp share`, `/ecp tracker` — Open a specific tab
- Also accessible from the **Addon Compartment** (left-click toggles planner, right-click/Shift-click opens ElvUI options).

## Requirements & Installation
- **Required**: ElvUI
- **Optional**: Auctionator (live prices & multi-search), Whisper Messenger (for Whisper Messenger DataBar glow alerts)
1. Copy the `ElvUI_ConsumePlanner` folder into `_forever_/Interface/AddOns/`.
2. Enable it alongside `ElvUI` (disable standalone `ConsumePlanner` / `ArcAuras_Consumes` if you don't want `/consumes` overlap).
3. Run `/reload` in-game.
4. *(Optional)* Add the **Consumes** DataText under `/elvui` → **DataTexts** → **Panels**.

## SavedVariables
- Account: `ElvUIConsumePlannerDB`
- Character: `ElvUIConsumePlannerCharDB`
- Lists can be transferred between `ElvUI_ConsumePlanner`, standalone `ConsumePlanner`, and `ArcAuras_Consumes` via `ACS1:` strings on the **Share** tab.
