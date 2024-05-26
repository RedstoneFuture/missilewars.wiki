# Overview

To increase user-friendliness, MissileWars provides several menus for different applications. A distinction is made between the "**Hotbar Menu**" and "**Inventory Menu**" types.

# Game-Join Menu

**Menu-Type:** Hotbar menu

![Screenshot_Hotbar](https://github.com/RedstoneFuture/missilewars/assets/4140635/2ad5d54c-6d65-4464-8a60-f131d3c13902)

The XXX is automatically opened in the game phase "Lobby" after entering and can be freely configured.

```
  hotbar_menu:
    game_join_menu:
      items:
        <selection name>:
          […]
```

| Config section | Type | Description |
|:---|:---|:---|
| `display_name` | String | the display name of the item |
| `material` | String | the Bukkit MATERIAL name of the item |

## Material

- The material definition supports the `{player-team-name}` placeholder to replace it with `LEATHER_HELMET` in the team color.
- The material definition supports also [Player Heads](https://minecraft-heads.com) using `basehead-<base64 key>`.