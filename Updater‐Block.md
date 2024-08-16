# Overview

Our MissileWars plugin uses WorldEdit or FastAsyncWorldEdit ("FAWE") on your server to place the Missile schematics. While WorldEdit works synchronously, FAWE is asynchronous (and therefore more performant). That's why the Missiles don't get a block update with the schematic paste on FAWE and therefore don't fly by themselves. As a solution for this, the missiles need a temporary "Updater-Block" (or "Starter / Replacer Block") that automatically receives a block update after the paste and then is removing from the missile by our plugin. Players will not see the Updater-Block during the game, as it will all happen very quickly.

![Screenshot](https://user-images.githubusercontent.com/4140635/167314237-aa2c2ee1-61f5-4cea-957f-89e85406daab.png)

# Changing Default Schematics