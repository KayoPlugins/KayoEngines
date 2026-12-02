# ⚙️ KayoEngines

**Modular Gem Engine, Dwarven Foundry v2 GUI, 3D Orbital Gems & Geological Rifts for Paper & Purpur [1.21.1+ | Java 21].**

[![SpigotMC](https://img.shields.io/badge/SpigotMC-Download%20Free-EE8A19?style=for-the-badge&logo=spigotmc&logoColor=white)](SEU_LINK_SPIGOT_AQUI)
[![Releases](https://img.shields.io/badge/GitHub-Official%20Releases-00D26A?style=for-the-badge&logo=github&logoColor=white)](SEU_LINK_RELEASES_AQUI)
[![Discord](https://img.shields.io/badge/Discord-Official%20Community-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/aruHHdsxTG)

---

## 🎥 In-Game Showcase

Watch the full demonstration (Foundry v2 GUI, Gem Socketing, 3D Orbital Gems & Geological Rifts):  
👉 **[Watch on YouTube](https://youtu.be/h1J6ZZ6hiRo)**

---

## ⚖️ Free vs. Premium Comparison

| Feature | 📦 KayoEngines Free (`v1.0.0`) | 💎 KayoEngines Premium (`v1.0.0`) |
| :--- | :--- | :--- |
| **Two-Phase Anti-Dupe Engine** | ✔ Included (crash recovery + `/kengines claim`) | ✔ Included (crash recovery + `/kengines claim`) |
| **Socket Storage Mode** | `ITEM` only (PDC tool-bound sockets) | ✔ `ITEM` + **`PLAYER`** (account/tool-group SQL) |
| **Database & Networks** | Local SQLite | SQLite or **MySQL / MariaDB** with HikariCP |
| **Dwarven Forge GUI (`/forge`)** | ✔ Included (clean Vanilla GUI fallback) | ✔ **Foundry v2 Resource Pack** (`1.20 – 1.21.3`) + Vanilla fallback |
| **3D Tool-Anchored Orbital Gems** | ❌ Not included | ✔ **3D `ItemDisplay` Orbits** (`HELD_TOOL_ORBIT`, `ADAPTIVE_ORBIT`, `BODY_HALO`, `TARGET_BLOCK_ORBIT`) |
| **Geological Rifts** | ❌ Disabled | ✔ **Multi-Stage Rifts** (`INDIVIDUAL`, `GLOBAL`, `PARTY` via KayoSkills/API) |
| **Modular Tiers & XP Evolution** | ✔ Included (`tiers.yml`, `progression.yml`, `world-profiles.yml`) | ✔ Included (`tiers.yml`, `progression.yml`, `world-profiles.yml`) |
| **Bundled & Custom Gems** | Free gems (`crimson_ruby`, `glacial_sapphire`, `void_amethyst` + `FREE` custom gems) | ✔ Unlimited + **`PREMIUM`** gems (`spectral_core` & custom `PREMIUM` gems/recipes) |
| **Localization (`en_US` & `pt_BR`)** | ✔ Full parity + live `/kengines lang` | ✔ Full parity + live `/kengines lang` |
| **Integrations** | Vault, PlaceholderAPI & `KayoGemsApi` | ✔ Vault, PlaceholderAPI, **KayoSkills Party Hook** & `KayoGemsApi` |

---

## 💻 Commands & Permissions

### Player Commands (`kayoengines.use`)
* `/kengines` *(aliases: `/forge`, `/kayoengines`, `/engines`, `/kgems`, `/gems`, `/gemas`)* — Opens the Dwarven Forge socketing GUI for the held tool.
* `/kengines craft [recipe]` — Opens the Gem Crafting GUI or crafts a specific recipe directly.
* `/kengines inspect` — Displays detailed metadata for the held gem or socketed tool.
* `/kengines list` — Lists all loaded gems available to your server edition.
* `/kengines claim` — Claims pending gems or Rift rewards stored in your Pending Vault.
* `/kengines status` — Displays edition, license status, database dialect, storage mode, and config warnings.

### Admin Commands (`kayoengines.admin`)
* `/kengines lang [en_US | pt_BR]` — Switches the global plugin language live (persists to `config.yml` preserving comments).
* `/kengines give <player> <gemId> [level]` — Gives a physical gem item (or parks in Pending Vault if inventory is full).
* `/kengines givesocket <player> [amount]` — Gives Socket Unlocker item(s) to the target player.
* `/kengines unlock [player]` — Unlocks +1 socket directly on the target player's held tool.
* `/kengines xp <player> <add <amount> | confirm>` — Grants evolution XP or confirms pending evolution on a held gem.
* `/kengines tier <player> set <tierId>` — Sets the tier of the physical gem held by the target player.
* `/kengines rift <spawn | stop | status>` — Spawns, stops, or checks Geological Rift events *(Premium)*.
* `/kengines cleardisplays` — Sweeps active/orphaned 3D orbital gem & Rift display entities *(Premium)*.
* `/kengines reload` — Safely closes open Forge GUI sessions and reloads configs, registries, and locales.

---

## 📊 PlaceholderAPI Variables

*(Zero synchronous SQL on the main thread. Also aliased under `%engines_*%`, `%kayogems_*%`, and `%gems_*%`.)*

* `%kayoengines_edition%` — Active edition (`Free` or `Premium`).
* `%kayoengines_storage_mode%` — Active socket storage backend (`ITEM` or `PLAYER`).
* `%kayoengines_orbital_mode%` — Active 3D orbital mode or `DISABLED`.
* `%kayoengines_active_rifts%` — Total active Geological Rifts across all worlds.
* `%kayoengines_has_active_rift%` — `true` / `false` if the player currently owns an active Rift.
* `%kayoengines_held_sockets_used%` — Filled sockets on the held compatible tool.
* `%kayoengines_held_sockets_unlocked%` — Effective unlocked sockets on the held tool (including `kayoengines.sockets.<n>`).
* `%kayoengines_held_sockets_max%` — Maximum sockets allowed on the held tool.
* `%kayoengines_pending_rewards%` — Cached unclaimed rewards waiting in `/kengines claim`.

---

## 💎 Upgrade to Premium

Want to unlock **Foundry v2 Resource Pack Visuals**, **3D Orbital Gems**, **Geological Rifts**, **`PLAYER` Storage**, and **MySQL (HikariCP)**?  
Join our **[Official Discord Server](https://discord.gg/aruHHdsxTG)** and open a ticket to get your Ed25519 lifetime license!
