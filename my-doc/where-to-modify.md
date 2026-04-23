Mostly yes, but let me be precise — there are actually **three places** you can safely change:

---

**1. `OpenRA.Mods.CA/` — C# code**
New traits, behaviors, order generators, UI widgets. Compiled into `OpenRA.Mods.CA.dll`. This is where new mechanics go.

**2. `mods/ca/` — YAML/Lua/assets**
Unit stats, weapons, maps, missions, UI layouts, sounds. Pure data, no compile needed. This is where most balance and content changes go.

**3. `mods/ca/fluent/` — localization**
Display names, tooltips, descriptions.

---

**The engine is NOT re-fetched on every build** — only when the `ENGINE_VERSION` in `mod.config` doesn't match what's already in `./engine/VERSION`. So in practice it's a one-time download. But the point still stands: `./engine/` is treated as a read-only dependency. Any edits you make there will be **wiped** the next time the engine version bumps.

---

**The one exception:** if you need behavior that the engine doesn't expose at all (something deep in `OpenRA.Game`, `OpenRA.Mods.Common`, or `OpenRA.Mods.Cnc`), you'd need to fork the engine repo (`Inq8/OpenRA`, branch `ca-engine`) and point `AUTOMATIC_ENGINE_SOURCE` in `mod.config` to your fork. That's a significant commitment though — for most improvements you'll never need it.

**Rule of thumb:**
- Content/balance change → `mods/ca/` YAML
- New mechanic/behavior → `OpenRA.Mods.CA/` C#
- Something the engine fundamentally doesn't support → fork the engine