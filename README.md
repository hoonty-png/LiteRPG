# LiteRPG
Zero-bloat RPG engine (Injuries, 6-Slot Pack, Money, 7 Skills &amp; Missions) built for F2P context limits and novel-style play. 0t dormant / ~12–50t active.

# LiteRPG

A zero-bloat, stack-safe RPG engine for AI Dungeon (**Injury + 6-Slot Pack + Money + 7-Skill Leveling + 1-Spotlight Missions**). Built for **F2P (2k–4k)** models, mobile iPad editing, and stacking cleanly alongside **Universal-Day-and-Bond-Tracker**, **StoryGuard**, and **ProseCraft**.

* **Token Cost:** `0t` dormant on quiet turns | `~12–50t` max on active combat, gear, or mission turns.
* **True Blank-Slate Start:** Begins with `Fine` health, `0` money, empty `0/6` Pack, no missions, and all 7 skills at `Lv 0 (0/3 XP)`.

---

## Features
* **7 Universal Skills (`Lv 0–5`):** `Combat`, `Stealth`, `Craft`, `Survival`, `Mind`, `Magic`, `Tech` with fail-forward XP (`+2 XP` on Fail, `+1 XP` on Success; curve `3/5/8/12/16`).
* **2d6 Tiered Outcomes:** `6-` Fail (escalation), `7–9` Mixed Success (rotating genre-matched cost), `10+` Clean Success.
* **4-Tier Injury Loop:** `Fine → Bruised → Wounded → Critical` with Difficulty-scaled roll penalties (`0` to `-3`) and optional `Output` auto-scan.
* **6-Slot Pack + Single Currency:** Stackable items `(x2)`, `[+Skill]` tool bonuses (`+1` roll, `0` tokens), fuzzy `/use` & `/drop`, auto-healing medical items, and empty-pocket protection.
* **1-Spotlight Missions:** Track up to 4 missions in `RPG - Sheet` while injecting only the `*` Active Spotlight (`~10–18t`), with step progress `[1/3]`, next-step hints, pre-loaded payouts, and `/job` contracts.
* **Genre Presets & Difficulty:** `Fantasy | Sci-Fi | Survival | Mashup | Custom` and `Story | Normal | Hard | Brutal`.
* **Retry & Undo Safe:** Preserves active rolls on Retry and automatically rewinds your Sheet on Undo/Erase.
* **2k–3k Auto-Throttle:** Detects tight `info.maxChars` windows (`<= 10,500`) and forces `Keyword-Gated` mode automatically.

---

## Commands (Type on Their Own Line)
Works in both **Story** and **Do** input modes:

* **Info:** `/rpg` (or `/stats`, `/pack`), `/help`
* **Injuries:** `/hurt <wound>`, `/heal [wound|all]`
* **Pack & Money:** `/add <item>`, `/use <item>`, `/drop <item>`, `/pay <n>`, `/earn <n>`, `/money <n>`
* **Missions:** `/quest <title> [steps] (Day X) (+money, +Skill, Item)`, `/focus <#|word>`, `/note <hint>`, `/step`, `/done [n]`, `/fail`, `/abandon`, `/job`, `/accept`
* **Settings:** `/diff <story|normal|hard|brutal>`, `/genre <fantasy|scifi|survival|mashup>`, `/reset`

### Optional Inline `[brackets]` Inside Actions
* Skills: `[combat]`, `[stealth]`, `[craft]`, `[survival]`, `[mind]`, `[magic]`, `[tech]`
* Modifiers: `[easy]` (`+2`), `[hard]` (`-2`), `[brutal]` (`-3`), `[noroll]`

---

## Recommended Stack Order (Adventure Scripts)
1. **Universal-Day-and-Bond-Tracker** *(injects `[STORY TIME]` & NPC bonds at `info.memoryLength`)*
2. **StoryGuard** *(anti-slop & pacing; place above other `Output` parsers if using `Block` mode)*
3. **ProseCraft** *(dynamic mood & voice cards)*
4. **LiteRPG** *(reads `[STORY TIME]` for deadlines/sleep and splices tactical cues at the bottom of context)*
