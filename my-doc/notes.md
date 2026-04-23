Let me explore the repo structure thoroughly before summarizing.

I'll systematically gather information about this repository. Let me start by reading the key configuration and documentation files.

Now let me check the GitHub workflows and read some key YAML files from the mod:

Let me check the C# project file and CI/CD workflows:

Perfect! Now let me check the engine directory structure and look at a few key C# files to understand the mod architecture:

Let me check the main rules directory to understand the game content structure:

Now let me compile all this information into a comprehensive summary:

Here's a concise breakdown of the repo:

---

## What this is

**Combined Arms** — a mod for the [OpenRA](https://www.openra.net/) open-source real-time strategy engine, based on Command & Conquer (Red Alert / Tiberian Dawn). It extends the engine with new factions, units, maps, and campaign missions.

---

## Languages & Tools

| Layer | Language / Tool |
|---|---|
| Game logic & traits | **C#** (.NET 6.0 or Mono) |
| Game content/rules | **YAML** (MiniYAML — OpenRA's custom format) |
| Map scripting | **Lua** |
| Localization | **Fluent** (.ftl files) |
| Build (Unix) | **Make** + shell scripts |
| Build (Windows) | **PowerShell** (`make.ps1`) |
| CI/CD | **GitHub Actions** |
| Packaging | AppImage (Linux), DMG (macOS), NSIS installer (Windows) |

---

## Key Files & Folders

- **`CombinedArms.sln`** — Visual Studio solution; ties together the mod's C# project and the engine projects
- **`mod.config`** — Central config: mod ID, engine version, packaging names, Discord app ID
- **`Makefile` / `make.ps1`** — Build orchestration: fetch engine, compile, validate YAML, check Lua syntax
- **`fetch-engine.sh`** — Auto-downloads the correct OpenRA engine version from GitHub
- **`launch-game.sh/cmd`** — Launchers for running the game locally
- **`OpenRA.Mods.CA/`** — All C# code: unit traits, activities (movement/combat behavior), projectiles, warheads, UI widgets, Lua scripting bindings
- **`mods/ca/`** — All game content:
  - `rules/` — unit/building definitions (vehicles, infantry, aircraft, ships, structures, Scrin faction)
  - `weapons/` — weapon and explosion definitions
  - `sequences/` — sprite animation configs
  - `tilesets/` — 7 terrain types (temperate, snow, desert, jungle, winter, barren, interior)
  - `maps/` — 489+ multiplayer maps
  - `missions/` — single-player and 52 co-op campaign missions
  - `chrome/` — UI layout files (menus, HUD, lobby)
  - `fluent/` — localization strings
  - `bits/` — raw sprite assets (.shp, .pal, .r8)
- **`.github/workflows/`** — CI runs code style checks, YAML validation, and Lua syntax checks on every push; release workflow builds platform installers on tag

---

## Architecture in a nutshell

The engine uses a **trait-based component system** — units and buildings are composed from small reusable traits defined in YAML, with behavior implemented in C#. The mod layer (`OpenRA.Mods.CA`) adds new traits on top of the base engine (`OpenRA.Mods.Common` + `OpenRA.Mods.Cnc`). Map logic is scripted in Lua. The whole thing is data-driven: changing a unit's stats, weapons, or animations is a YAML edit, no recompile needed.