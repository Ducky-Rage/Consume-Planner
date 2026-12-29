# Consume Planner Standalone

A lightweight, standalone World of Warcraft: Forever raid consumable planner — no ElvUI or ArcAuras required.

Based on the Consume Planner module from Arc Auras, redesigned with a clean, flat dark interface and crisp 1px borders.

## Features
- **Raid Night Planning**: Ready-made class/spec templates (with automatic spec detection) or custom lists that calculate required quantities based on raid hours, pulls, and deaths.
- **Stacking & Clash Detection**: Groups items by Damage, Utility, and Defensive tags and warns about shared buff slots or overlapping cooldowns.
- **Multi-Source Counting**: Tracks what you own across **bags, bank, mail, and alts** — including weapon oil charges and equivalent/upgrade items.
- **Bank Helper**: One-click **Take / Deposit** with automatic stack splitting and partly-used-charge priority. Works via a side tab on Blizzard's bank frame or a movable floating bar alongside bag addons.
- **Auction House & Auctionator Integration**: Built-in **Buy Consumes** tab with a **Buy next** queue and price-cap skipping, plus live pricing and multi-search when Auctionator is installed.
- **On-Screen Trackers**: Two movable checklist boxes (**Raid Night** and **Stock**) with `Full box` / `Icon when needed` modes, `List` / `Icons only` layouts, live buff & weapon-enchant tracking, optional **click-to-use** (right-click for off-hand oils), combat lockdown safety, and 7 load conditions (group, instance, resting, combat, ready check, pull countdown, near a pull).
- **Raid Join Prompt**: Optional prompt to pick and track a list when joining a group/raid or entering a raid instance (deferred in combat).
- **Import / Export**: Share lists using compact `ACS1:` text strings (compatible with ElvUI Consume Planner and Arc Auras).
- **Multiple Views**: Switch between Table, Progress rows, Grouped, and Icon grid views with Shift-click item link insertion.

## Slash Commands
- `/cp`, `/consumes`, or `/consumeplanner` — Toggle the planner window
- `/cp raid`, `/cp stock`, `/cp lists`, `/cp share`, `/cp tracker`, `/cp settings` — Open a specific tab
- Also accessible from the **Addon Compartment** (left-click toggles planner, right-click/Shift-click opens Settings).

## Installation
1. Copy the `ConsumePlanner` folder into `_forever_/Interface/AddOns/`.
2. *(Optional)* Install **Auctionator** for live AH pricing and multi-search.
3. Disable other Consume Planner variants if you don't want them sharing `/consumes`.
4. Run `/reload` in-game.

## SavedVariables
- Account: `ConsumePlannerDB`
- Character: `ConsumePlannerCharDB`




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
