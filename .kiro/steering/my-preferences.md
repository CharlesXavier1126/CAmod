# Kiro Coding Preferences — CAmod

## Codebase Scope
- The full codebase is within the CAmod root folder
- Kiro may read any file in this folder when gathering context, including files listed in .gitignore

## Kiro Behavior Rules
- NEVER modify any existing file without explicit permission for that specific query
- Always confirm with me before making any file changes
- When providing code changes, always provide the complete file content — not partial snippets — since I copy-paste manually and may further edit myself
- If original code has some comments, keep them when you modify my code

## Communication Style
- After you give me the code change suggestion, I will usually manual copy and paste, and probably further modify by myself. So in your follow-up context, remember to check the code in the actual file changed and saved by me, NOT directly use the code you provide.
- Explain the reasoning behind technical recommendations

## Project Architecture
- This is a mod for the OpenRA engine (C&C Combined Arms mod, mod ID: `ca`)
- The engine is a separate dependency fetched at build time into `./engine/` — do NOT suggest modifying engine files unless explicitly asked
- Mod-specific C# code lives in `OpenRA.Mods.CA/`
- Game content (units, weapons, rules) is defined in YAML under `mods/ca/`
- Map scripting uses Lua under `mods/ca/maps/` and `mods/ca/missions/`

## Where to Make Changes
- Unit/building stats (speed, HP, cost, damage, range): edit `mods/ca/rules/*.yaml` — no recompile needed
- Weapon and projectile behavior: edit `mods/ca/weapons/*.yaml`
- Sprite animations: edit `mods/ca/sequences/*.yaml`
- New game mechanics or traits: add C# to `OpenRA.Mods.CA/Traits/`
- New unit orders or input behavior: add C# to `OpenRA.Mods.CA/Orders/`
- UI layout and chrome: edit `mods/ca/chrome/*.yaml`
- Localization strings: edit `mods/ca/fluent/*.ftl`
- Never touch `OpenRA.Mods.Common` or `OpenRA.Mods.Cnc` — those are engine-level and will be overwritten on engine re-fetch

## Build & Tooling
- Build system: `make` (Linux/macOS) or `make.ps1` (Windows PowerShell)
- Runtime: .NET 6.0 (primary), Mono 6.12+ (alternative)
- To build: `make` or `.\make.ps1 all`
- To validate YAML: `make test` or `.\make.ps1 test`
- To check Lua syntax: `make check-scripts` or `.\make.ps1 check-scripts`
- To check C# style: `make check` or `.\make.ps1 check`
- CI runs on GitHub Actions (`.github/workflows/ci.yaml`) on every push

## C# Conventions
- Traits follow OpenRA's trait/trait-info pattern: a `*Info : TraitInfo<*>` class holds YAML-loaded fields, the trait class holds runtime state
- Use `[Desc("...")]` attributes on trait info fields — these appear in the in-game actor editor
- Order generators extend `OrderGenerator` and override `OrderInner()`, `Render()`, `GetCursor()`
- Right-click in a custom order generator should call `world.CancelInputMode()` and yield break
- Activities extend `Activity` and are queued on actors via `actor.QueueActivity()`

## YAML Conventions
- Indentation is tabs (not spaces)
- Unit definitions are keyed by internal actor name (e.g. `E1`, `1TNK`)
- Traits are listed under the actor key; trait fields are indented one level deeper
- Prefix `-` on a trait name removes an inherited trait (e.g. `-Mobile:`)
- `~` prefix on a package path means optional (won't error if missing)
- `^` prefix refers to engine-relative paths
- `$` prefix refers to the mod's own package
