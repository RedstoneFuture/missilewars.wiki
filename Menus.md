# Overview

To increase user-friendliness, MissileWars provides several menus for different applications. A distinction is made between the "**Hotbar Menu**" and "**Inventory Menu**" types.

# Game-Join Menu

**Menu-Type:** Hotbar Menu

![Screenshot_Hotbar](https://github.com/RedstoneFuture/missilewars/assets/4140635/2ad5d54c-6d65-4464-8a60-f131d3c13902)

The Game-Join Menu is automatically opened in the game phase "Lobby" after entering, and can be freely configured.

## Configuration

```
menus:
  hotbar_menu:
    game_join_menu:
      items:
        team_selection:
          display_name: '&eTeam Selection'
          material: '{player-team-name}'
          slot: 2
          priority: 0
          lore:
          - '&2Right click to open the'
          - '&2team selection menu!'
          left_click_actions: []
          right_click_actions:
          - '[player-cmd] mw teammenu'
        […]
```

| Config section | Input-Format | Description |
|:---|:---|:---|
| `display_name` | String | the display name of the item |
| `material` | String | the [Bukkit Material](https://jd.papermc.io/paper/1.20.6/org/bukkit/Material.html#LEATHER_HELMET) name of the item |
| `slot` | Integer | the target slot for the item |
| `priority` | Integer | the display-priority for the View-Requirement (default: 0) |
| `view_requirement` | requirement | the View-Requirement (**optional**, default: NULL) |
| `lore` | List of Strings | the item-description aka. "lore" (default: empty) |
| `left_click_actions` | List of Strings | the action definition for an item left-click (default: empty) |
| `right_click_actions` | List of Strings | the action definition for an item right-click (default: empty) |

### Display-Name & Lore

- The display-name and lore definition supports [PlaceholderAPI](https://www.spigotmc.org/resources/6245) placeholders

### Material

- The material definition supports the `{player-team-name}` placeholder to replace it with `LEATHER_HELMET` in the team color
- The material definition also supports [Player Heads](https://minecraft-heads.com) using `basehead-<base64 key>`

### Slot

![grafik](https://github.com/RedstoneFuture/missilewars/assets/4140635/53a2db3d-637a-4d7e-9a68-d50b0aa86a1a)

### Click-Actions (Left / Right)

- Syntax of action specification: `<action type> <definition>`
- The action definition supports the `%prefix%` placeholder
- The action definition also supports [PlaceholderAPI](https://www.spigotmc.org/resources/6245) placeholders

#### Action Types:

| Action Type | Description |
|:---|:---|
| `[player-cmd]` | execute a player command |
| `[console-cmd]` | execute a console command |
| `[player-msg]` | send a message to the player |
| `[game-msg]` | send a broadcast-message to all players in player's game |
| `[team-msg]` | send a broadcast-message to all players in player's team |
| `[server-msg]` | send a broadcast-message to all players in the server |