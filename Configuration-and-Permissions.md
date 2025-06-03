# ⚙️ Configuration and Permissions

This page describes all commands and permissions available in the **GemstonePlugin**.  
There is **no config.yml**—all features and behaviors are hardcoded and not configurable.

---

## 🛠️ Commands

**Usage:**  
`[]` = optional argument, `<>` = required argument

| Command                 | Usage                                                        | Description                                 | Permission                       |
|-------------------------|--------------------------------------------------------------|---------------------------------------------|-----------------------------------|
| /givegem                | /givegem <blazite\|aquaryte\|terranox\|voltaryn\|noctyra> [player] | Gives a specified gemstone to a player      | gemstones.givegem                |
| /giverandomizer         | /giverandomizer <amount> [player]                            | Gives a Gemstone Randomizer to a player     | gemstones.giverandomizer         |
| /givelootbox            | /givelootbox <player>                                        | Gives a Loot Box to a player                | gemstones.givelootbox            |
| /deathdebuff            | /deathdebuff <remove\|apply> [player]                        | Apply or remove death debuff from a player  | gemstones.deathdebuff            |
| /givebinder             | /givebinder <amount> [player]                                | Gives a Gemstone Binder                     | gemstones.givebinder             |
| /giverevivebook         | /giverevivebook <amount> [player]                            | Gives a revive book                         | gemstones.giverevivebook         |
| /reloadrevivefile       | /reloadrevivefile                                            | Reloads the revive file                     | gemstones.reloadrevivefile       |
| /removedeathban         | /removedeathban <player>                                     | Remove deathban for a player                | gemstones.deathban.remove        |
| /deathban               | /deathban <player>                                           | Apply deathban for a player                 | gemstones.deathban               |

---

## 🗝️ Permissions

| Permission                           | Description                                               | Default |
|---------------------------------------|-----------------------------------------------------------|---------|
| gemstones.givegem                    | Allows use of `/givegem`                                  | op      |
| gemstones.giverandomizer             | Allows use of `/giverandomizer`                           | op      |
| gemstones.givelootbox                | Allows use of `/givelootbox`                              | op      |
| gemstones.deathdebuff                | Allows use of `/deathdebuff`                              | op      |
| gemstones.givebinder                 | Allows use of `/givebinder`                               | op      |
| gemstones.giverevivebook             | Allows use of `/giverevivebook`                           | op      |
| gemstones.reloadrevivefile           | Allows use of `/reloadrevivefile`                         | op      |
| gemstones.deathban                   | Allows use of `/deathban`                                 | op      |
| gemstones.deathban.remove            | Allows use of `/removedeathban`                           | op      |
| gemstones.deathban.bypass            | Player is never affected by deathban                      | op      |
| gemstones.supergem.cooldown.bypass   | Bypass the Super Gemstone’s cooldown                      | op      |

---

## 📝 Notes

- All permissions default to **op**. Assign them using your permissions plugin (such as `LuckPerms`).
- There is **no in-game configuration**—all plugin behavior is fixed.
- For more information on item usage and gameplay mechanics, see the respective wiki pages.

---

Return to [Home](Home)