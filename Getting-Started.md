With the first installation all files are generated and with the second restart they are all fully loaded and usable.

# 1. Lobby Check

The arena files with the configuration and the template world located in the (`/MissileWars/arenas`) folder. These files are all fine.

The lobby configuration located in the (`/MissileWars/lobbies`) folder. In the default lobby (`lobby0.yml`) you only have to check at the beginning if the `world` setting is pointing to a world it also exists on your server, because the lobby - unlike the arena - is not created temporarily by the plugin.

```
[...]
name: "lobby0"
display_name: "&eDefault game"
world: "world"
[...]
```

# 2. Generate a Game Sign

Find any place on your server and place a sign on the wall. Any sign material can be used. The sign must not be standing.

The first line of the tag contains the keyword `[missilewars]`. The second line contains the name of the lobby: `lobby0`.

![167312163-d6d573e4-6658-450b-b276-757e1f45f1d0](https://user-images.githubusercontent.com/4140635/167312481-516bff4b-bf99-4538-b3e6-826a19bdf879.png)

![167312196-f91fad09-6afe-410a-9c43-ac42c38a7a84](https://user-images.githubusercontent.com/4140635/167312500-88c5c539-a56f-4755-a71b-29e0bfca7230.png)

# 3. Game-Join

Finished! Now you and your test partner can right-click on the sign to go to the lobby. In the lobby, you can wait util the waiting time is done or as an Admin you can use the `/mw start` command.

You will be teleported to the arena and can play.