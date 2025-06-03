# 🛠️ Commands and Admin Tools

This page lists all player and admin commands available in the **GemstonePlugin**, along with their descriptions, usage, and required permissions.  
For permissions setup, see [Configuration and Permissions](Configuration-and-Permissions).

---

## 📋 Command List

### `/givegem`
- **Description:** Gives a specified gemstone to a player.
- **Usage:** `/givegem <blazite|aquaryte|terranox|voltaryn|noctyra> [player]`
- **Permission:** `gemstones.givegem`

---

### `/giverandomizer`
- **Description:** Gives a Gemstone Randomizer item to a player.
- **Usage:** `/giverandomizer <amount> [player]`
- **Permission:** `gemstones.giverandomizer`

---

### `/givelootbox`
- **Description:** Gives a Loot Box item to a player.
- **Usage:** `/givelootbox <player>`
- **Permission:** `gemstones.givelootbox`

---

### `/deathdebuff`
- **Description:** Apply or remove death debuff from a player.
- **Usage:** `/deathdebuff <remove|apply> [player]`
- **Permission:** `gemstones.deathdebuff`

---

### `/givebinder`
- **Description:** Gives you a Gemstone Binder.
- **Usage:** `/givebinder <amount> [player]`
- **Permission:** `gemstones.givebinder`

---

### `/giverevivebook`
- **Description:** Gives you a revive book.
- **Usage:** `/giverevivebook <amount> [player]`
- **Permission:** `gemstones.giverevivebook`

---

### `/reloadrevivefile`
- **Description:** Reloads the revive file.
- **Usage:** `/reloadrevivefile`
- **Permission:** `gemstones.reloadrevivefile`

---

### `/removedeathban`
- **Description:** Remove deathban for a player.
- **Usage:** `/removedeathban <player>`
- **Permission:** `gemstones.deathban.remove`

---

### `/deathban`
- **Description:** Apply deathban for a player.
- **Usage:** `/deathban <player>`
- **Permission:** `gemstones.deathban`

---

## 🛡️ Special Admin Permissions

| Permission                             | Effect                                      | Default |
|-----------------------------------------|---------------------------------------------|---------|
| `gemstones.deathban.bypass`             | Player is never affected by deathban        | op      |
| `gemstones.supergem.cooldown.bypass`    | Bypass the Super Gemstone’s cooldown        | op      |

---

## 📝 Notes

- All commands require OP by default unless permissions are delegated via a permissions plugin (e.g., LuckPerms).
- Use these tools to manage gemstone distribution, player status, and plugin features.
- For a full permissions table, see [Configuration and Permissions](Configuration-and-Permissions).

---

Return to [Home](Home)