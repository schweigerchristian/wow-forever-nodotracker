# Changelog

## 1.2.0 – 2026-12-28

- New: history graph for the last 14 days, opened with the arrow at the bottom of the window. Bars for experience and net gold per day, a line for the gold balance, details per day on mouseover
- Daily values are recorded per character from this version on; earlier days stay empty
- The window now always grows downwards

## 1.1.2 – 2026-11-29

- Fixed: Lua error while loading – the mode dropdown asked for the saved settings before they were loaded

## 1.1.1 – 2026-11-28

- Author is now Nodormi (`.toc`, license); removed the website link from the `.toc`
- `.toc`: addon list icon, category, German notes, website and license fields
- MIT license
- Addon files moved to the repository root, so the repo can be cloned straight into `AddOns/NodoTracker`

## 1.1.0 – 2026-11-26

- Window rebuilt from the parts of Blizzard's damage meter (atlases, dropdown templates, menu system)
- `[time]` top left, yellow dropdown for This Session / Overall, gear menu, minimize button
- Rows: Level (ETA, % / XP left / current / max), Experience (/h, kills + quests + other), Gold (/h, net, income / spending)
- Kill XP detected via the localized XP chat message (combat log is not available to addons on 12.x)
- Quest XP via `QUEST_TURNED_IN`
- Settings moved into Blizzard's Options → AddOns
- Fixed: "blocked from an action" popup caused by registering `COMBAT_LOG_EVENT_UNFILTERED`
- Fixed: addon aborted on load (font strings without font, removed `OptionsSliderTemplate`)
- Slash command is now `/ntr` (also `/nodotracker`); `/ntr debug` added

## 1.0.0 – 2026-11-26

- First version: XP and gold for this session and overall
