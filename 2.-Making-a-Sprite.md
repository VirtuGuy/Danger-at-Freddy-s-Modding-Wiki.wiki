To make a sprite, create a folder called `sprites` inside of your mod folder. Next, insert a PNG file and name it anything you want. If you want to replace an already existing texture, whether it's one ingame or from a mod, then name the file to have the same name as the sprite you are trying to replace. Custom sprites can also have an INI file, but it is not required. However, INI files do **not** work with ingame sprites that are being replaced.

Metadata for sprites are structured like this:

```ini
[sprite]
frames=1      // The amount of frames in your sprite.
speed=0       // How many frames per second your sprite is.
x_orig=0      // The X origin of your sprite.
y_orig=0      // The Y origin of your sprite.
```