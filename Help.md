This page should answer most common questions. For modpack related advice, please go to the [Modpack Tips](https://github.com/Project-Vyre/Finality-Genesis/wiki/Tips) page.

## Access to my world has been denied by Modpack Update Checker! What should I do?

If Modpack Update Checker has prevented you from launching your world, you can modify the world's `level.dat` file through [**Visual Studio Code**](https://code.visualstudio.com/) with the [**NBT Viewer**](https://marketplace.visualstudio.com/items?itemName=Misodee.vscode-nbt) extension by Misode installed *or* through [NBTExplorer](https://github.com/jaquadro/NBTExplorer).

The process of installing VSCode and the NBT Viewer extension should be fairly straightforward. As for NBTExplorer, you have to look for *Releases* and then download the artifact that has the `.msi` file extension and then run NBTExplorer from there.

After opening the world's `world.dat` file, locate **modpackInfo** as you scroll down the **data** list after expanding it. Click the remove button in VSCode then just Ctrl + S to save your modifications.

## What should be backed up in case something goes wrong?

Here are the folder paths. Subsitute `.minecraft` with the modpack's Instance name. If you are using the CurseForge app, it should be `curseforge/minecraft/Instances/Finality Genesis`.

| Location | Description |
| -------- | ----------- |
| `.minecraft/resourcepacks` | Contains your resourcepacks. |
| `.minecraft/essential` | Contains your Essential related data and screenshot metadata. |
| `.minecraft/saves` | Contains your world saves. |
| `.minecraft/screenshots` | Contains your screenshots if you took any memorable ones. |
| `.minecraft/schematics` | Contains all of your schematics saved with Create's Schematic and Quill Item. |
| `.minecraft/XaeroWaypoints` | Contains all of your Xaero's Minimap / World Map related waypoints. |
| `.minecraft/XaeroWaypoints_BACKUP032021` | or whichever name it has at the time of backup generation. Contains a backup of your Xaero's Minimap / World Map related waypoints. |
| `.minecraft/XaeroWorldMap` | Contains all of your Xaero's World Map related data. |
| `.minecraft/options.txt` | Contains your Minecraft settings and keybinds. |

## All the recipes are missing or the modpack isn't starting up! What do I do?

Here are a few possibilities that can be happening:

- You added one or more of the mods in the mod blacklist, please remove all of them. I will not address bug reports or crashes related to:
  - MCreator mods 
  - Oculus
  - and other mods in the blacklist.
- The modpack did not install properly for some reason.
  - I made sure that the modpack installs correctly through the CurseForge app before releasing an update, so you can't really blame it on me.
