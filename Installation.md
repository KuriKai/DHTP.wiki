### Doomsday Engine
**Doomsday 1.15** _Stable and older_

1. Add package to snowberry
2. Select package in snowberry before starting game

**Doomsday 2.0** _Unstable and newer_

Option A

1. Place in doomsday runtime folder
2. Select addon while in the doomsday game menu

Option B

1. Place in your addons folder
1. In Doomsday tell Doomsday where your addon folder is
1. Select addon while in the doomsday game menu



### Zdoom
As of the 2016/08/06 build, this version has been reorganized to address latent texture errors that occur as a result of the engine's method of loading and overwriting textures. Because of this, the installation method has changed slightly.

After downloading the zdoom-dhtp-20160806.zip (or later version), simply unzip the archive to wherever you wish to keep your add-ons. The rest of this example will use GZDoom and will assume that the archive has been extracted into the base GZDoom directory. You should end up with several Readme files and at least 4 PK3 files.

Once extracted, you'll need to open your gzdoom-.INI file in a text editor such as Notepad. Here we will be adding each PK3 file's path into its respective Autoload section. Scroll down to the section marked [doom.Autoload], add a line return and then enter the path to the appropriate PK3 for that section. It should look something like the following:

    [doom.Autoload]
    Path=$PROGDIR/zdoom-dhtp-20160806-doom.pk3

Scroll to the section marked [doom.doom2.Autoload] and repeat with the next file's path to end up with:

    [doom.doom2.Autoload]
    Path=$PROGDIR/zdoom-dhtp-20160806-doom2.pk3

Scroll to the section marked [doom.doom2.plutonia.Autoload] and repeat with the next file's path to end up with:

    [doom.doom2.plutonia.Autoload]
    Path=$PROGDIR/zdoom-dhtp-20160806-doom2.plutonia.pk3

And finally, scroll to the section marked [doom.doom2.tnt.Autoload] and repeat with the last file's path to end up with:

    [doom.doom2.tnt.Autoload]
    Path=$PROGDIR/zdoom-dhtp-20160806-doom2.tnt.pk3

Do note that load order within a section is important if a section contains paths to other resource packs already and that resources lower on a section's list can overwrite resources earlier in the list if they are trying to modify the same thing.

That's all there is to it! Save the INI file and load up GZDoom to enjoy all of the high resolution textures available!