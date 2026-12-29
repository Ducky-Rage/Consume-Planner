# Consume Planner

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
