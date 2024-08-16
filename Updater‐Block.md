# Overview

Our MissileWars plugin uses WorldEdit or FastAsyncWorldEdit ("FAWE") on your server to place the Missile schematics. While WorldEdit works synchronously, FAWE is asynchronous (and therefore more performant). That's why the Missiles don't get a block update with the schematic paste on FAWE and therefore don't fly by themselves. As a solution for this, the missiles need a temporary "Updater-Block" (or "Starter / Replacer Block") that automatically receives a block update after the paste and then is removing from the missile by our plugin. Players will not see the Updater-Block during the game, as it will all happen very quickly.

![Screenshot](https://user-images.githubusercontent.com/4140635/167314237-aa2c2ee1-61f5-4cea-957f-89e85406daab.png)

# The Updater-Block in your Schematic

If you would to change your Missile schematicsthe existlike deactivate the If you need to rework the existing missiles located in the `/MissileWars/missiles/` folder with placing of the replacer-block on start-position of the missile. Usually this is in front of the foremost piston or observer. So load the schematic one by one with FAWE, set the replacer-block in the right position and save it again.

# Update-Block Settings

[Here](/RedstoneFuture/missilewars/wiki/Getting-Started#2-checking-your-updater-block-setting) you find the compact snippets for the recommended configuration section based of your WorldEdit Solution.

The values are described [here](/RedstoneFuture/missilewars/wiki/Commands-and-Permissions#flag-arguments--live-settings) exactly, as you can test the behavior live in your Arena Area with the Past-Command (e.g. `/mw paste <missile> [flags, e.g. '-tempblock:true']`).