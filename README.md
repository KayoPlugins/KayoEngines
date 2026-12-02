# ⚙️ KayoEngines

**Modular Gem Engine, Dwarven Foundry v2 GUI, 3D Orbital Gems & Geological Rifts for Paper & Purpur [1.21.1+ | Java 21].**

[![Releases](https://img.shields.io/badge/GitHub-Official%20Releases-00D26A?style=for-the-badge&logo=github&logoColor=white)](SEU_LINK_RELEASES_AQUI)
[![Discord](https://img.shields.io/badge/Discord-Official%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/aruHHdsxTG)

---

## 🎥 In-Game Showcase

Watch the full demonstration (Foundry v2 GUI, Gem Socketing, 3D Orbital Gems & Geological Rifts):  
👉 **[Watch on YouTube](https://youtu.be/h1J6ZZ6hiRo)**

---

## ✨ Features (100% Free & Unlocked)

* **Two-Phase Anti-Dupe Engine:** Crash-safe transactions with Pending Vault (`/kengines claim`).
* **Flexible Storage & Database:** Supports `ITEM` (PDC tool-bound sockets) and `PLAYER` (account/tool-group SQL) on embedded **SQLite** or bundled **MySQL / MariaDB (HikariCP)**.
* **Dwarven Foundry v2 GUI (`/forge`):** Four dedicated menus (Forge, Crafting, Gem Codex, Gem Details) with official `KayoEngines-ResourcePack.zip` (`1.20 – 1.21.3`, `gui.use-resource-pack-icons: true`) and clean Vanilla fallback.
* **3D Tool-Anchored Orbital Gems:** Native `ItemDisplay` orbits (`HELD_TOOL_ORBIT`, `ADAPTIVE_ORBIT`, `BODY_HALO`, `TARGET_BLOCK_ORBIT`) with sneak-hide, owner visibility toggle, and configurable view range.
* **Geological Rifts:** Multi-stage fissure events (`OPENING`, `EXPANDING`, `ACTIVE`, `CLOSING`) with clickable instability markers and `INDIVIDUAL`, `GLOBAL`, and `PARTY` modes (`KayoSkills` hook or `RiftPartyProvider` API).
* **Modular Progression:** Independent `tiers.yml`, `progression.yml` (`AUTO` / `FORGE_CONFIRM`), `forge-recipes.yml`, and `world-profiles.yml`.
* **Live Bilingual Localization:** Full `en_US` & `pt_BR` support with live `/kengines lang <en_US|pt_BR>` switching.
* **Zero-Blocking Integrations:** `Vault`, `PlaceholderAPI`, `KayoSkills`, `ItemsAdder`, and `KayoGemsApi`.

---

## 💻 Commands & Permissions

### Player Commands (`kayoengines.use`)
* `/kengines` *(aliases: `/forge`, `/kayoengines`, `/engines`, `/kgems`, `/gems`, `/gemas`)* — Opens the Dwarven Forge socketing GUI for the held tool.
* `/kengines craft [recipe]` — Opens the Gem Crafting GUI or crafts a specific recipe directly.
* `/kengines inspect` — Displays detailed metadata for the held gem or socketed tool.
* `/kengines list` — Lists all loaded gems.
* `/kengines claim` — Claims pending gems or Rift rewards stored in your Pending Vault.
* `/kengines status` — Displays plugin status, database dialect, storage mode, and config warnings.

### Admin Commands (`kayoengines.admin`)
* `/kengines lang [en_US | pt_BR]` — Switches the global plugin language live (persists to `config.yml` preserving comments).
* `/kengines give <player> <gemId> [level]` — Gives a physical gem item (or parks in Pending Vault if inventory is full).
* `/kengines givesocket <player> [amount]` — Gives Socket Unlocker item(s) to the target player.
* `/kengines unlock [player]` — Unlocks +1 socket directly on the target player's held tool.
* `/kengines xp <player> <add <amount> | confirm>` — Grants evolution XP or confirms pending evolution on a held gem.
* `/kengines tier <player> set <tierId>` — Sets the tier of the physical gem held by the target player.
* `/kengines rift <spawn | stop | status>` — Spawns, stops, or checks Geological Rift events.
* `/kengines cleardisplays` — Sweeps active/orphaned 3D orbital gem & Rift display entities.
* `/kengines reload` — Safely closes open Forge GUI sessions and reloads configs, registries, and locales.

---

## 📊 PlaceholderAPI Variables

*(Zero synchronous SQL on the main thread. Also aliased under `%engines_*%`, `%kayogems_*%`, and `%gems_*%`.)*

* `%kayoengines_storage_mode%` — Active socket storage backend (`ITEM` or `PLAYER`).
* `%kayoengines_orbital_mode%` — Active 3D orbital mode or `DISABLED`.
* `%kayoengines_active_rifts%` — Total active Geological Rifts across all worlds.
* `%kayoengines_has_active_rift%` — `true` / `false` if the player currently owns an active Rift.
* `%kayoengines_held_sockets_used%` — Filled sockets on the held compatible tool.
* `%kayoengines_held_sockets_unlocked%` — Effective unlocked sockets on the held tool (including `kayoengines.sockets.<n>`).
* `%kayoengines_held_sockets_max%` — Maximum sockets allowed on the held tool.
* `%kayoengines_pending_rewards%` — Cached unclaimed rewards waiting in `/kengines claim`.

---

## 💬 Community & Support

Need help configuring or integrating KayoEngines?  
Join our **[Official Discord Server](https://discord.gg/aruHHdsxTG)**!
