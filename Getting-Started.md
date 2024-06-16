With the first [installation](/RedstoneFuture/missilewars/wiki/Installation-Steps), all files are generated and fully loaded.

# 1. Lobby Check

The arena files with the configuration and the template world area located in `/MissileWars/arenas/`. These files are fine so far and do not need to be adjusted for now.

The lobby configuration located in `/MissileWars/lobbies/`. In the default lobby (`lobby0.yml`) you only have to check if the `world` setting is pointing to a world it also exists on your server, at the beginning. Because the lobby - unlike the arena - is not created temporarily by the plugin. So, by default, you need a world "world" or you have to change the lobby-world setting here.

```
[…]
name: "lobby0"
display_name: "&eDefault game"
auto_load: true
world: "world"
[…]
```

# 2. Using of a Starter Block (FAWE only)

**Note:** If you use the normal "WorldEdit" instead of FastAsyncWorldEdit" ("FAWE") you can skip this part.

Our MissileWars plugin uses WorldEdit / FAWE to place the missile schemes. FAWE works asynchronously. That's why the missiles don't get a block update with the schematic paste and therefore don't fly by themselves. As a solution for this, the missiles need a starter block that automatically receives a block update after the paste and then is removing from the missile by our plugin. Players will not see the starter block during the game, as it will all happen very quickly.

## Check the Replacer-Block Material

In the main configuration file `config.yml` located in `/MissileWars/` you see the `replace` option-part with the defined replacer-block material. Now, you can change the material, if you wish.

```
replace:
  material: JUKEBOX
  after_ticks: 2
  radius: 15
```

## Re-Save the Missiles

Now, you need to rework the existing missiles located in the `/MissileWars/missiles/` folder with placing of the replacer-block on start-position of the missile. Usually this is in front of the foremost piston or observer. So load the schematic one by one with FAWE, set the replacer-block in the right position and save it again.

![Screenshot](https://user-images.githubusercontent.com/4140635/167314237-aa2c2ee1-61f5-4cea-957f-89e85406daab.png)

# 3. Generate a Game Sign

Find any place on your server and place a sign. Any sign materials can be used (Material-Tag: `#all_signs`).

The first line of the tag contains the keyword `[missilewars]` or `[mw]` (case-insensitive). The second line contains the name of the lobby: `lobby0` (case-sensitive).

![Screenshot](https://user-images.githubusercontent.com/4140635/167312481-516bff4b-bf99-4538-b3e6-826a19bdf879.png)

![Screenshot](https://user-images.githubusercontent.com/4140635/167312500-88c5c539-a56f-4755-a71b-29e0bfca7230.png)

> **Note:** "Hanging Signs" are small and therefore offer less space for the text. When using this signs, shorten the `sign` lines and the `game_state` messages in the `messages.yml` and the `name` in the arena configuration, that the generated texts are not sometimes cut off.

(The positions of the generated MissileWars signs are saved in the `/MissileWars/data/signs.json` file.)

# 4. Prevent "Moved too quickly" messages

By default, SpigotMC spams a warning message "<Player> moved too quickly!" in the console during the game. To prevent this, it's recommended to increase in the `spigot.yml` the `moved-wrongly-threshold` value from `0.0625` (= default) to `1.0625` or similar.

Info about SpigotMC configuration: https://www.spigotmc.org/wiki/spigot-configuration

# 5. Game-Join

Finished! Now you and your test partner can right-click on the sign to go to the lobby. In the lobby, you can wait util the waiting time is done or as an Admin you can use the `/mw start` command.

You will be teleported to the arena and can play.