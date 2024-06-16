This page should answer most common questions. For modpack related advice, please go to the [Modpack Tips](https://github.com/Project-Vyre/Finality-Genesis/wiki/Tips) page.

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

## How do I install REI?

> [!IMPORTANT]
> REI will no longer have built in compatibility with the modpack after 1.20.1 until its reliability issues have been fixed.

The modpack works with REI and even has compatibility with it, though with some minor inconveniences if REIPC does not yet support the JEI plugin that the mod uses.

### Using the CurseForge app

1. Click the three **circular dots** next to the <ins>orange</ins> `Play` button. This should open a menu with a bunch of options.
2. Click **Profile Options**
3. Under the header that says **Content Management** check the box that says: *Allow content management for this profile*
4. Click the little puzzle piece icon and search for the following mods:
  - [Roughly Enough Items](https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items)
  - [REI Plugin Compatibilities (REIPC)](https://www.curseforge.com/minecraft/mc-mods/roughly-enough-items-hacks)
  - [Roughly Enough Resources](https://www.curseforge.com/minecraft/mc-mods/roughly-enough-resources)
  - This is how my KubeJS script for handling everything REI related will determine if it should load or not.
5. Remove JEI and Just Enough Resources from the modpack by clicking the small trash can icon. However, **DO NOT** disable it! This will cause other mods to disable themselves.
6. You have successfully installed REI and REIPC into the modpack.

## All the recipes are missing or the modpack isn't starting up! What do I do?

Here are a few possibilities that can be happening:

- You added one or more of the mods in the mod blacklist, please remove all of them. I will not address bug reports or crashes related to:
  - MCreator mods 
  - Oculus
  - and other mods in the blacklist.
- The modpack did not install properly for some reason.
  - I made sure that the modpack installs correctly through the CurseForge app before releasing an update, so you can't really blame it on me.
