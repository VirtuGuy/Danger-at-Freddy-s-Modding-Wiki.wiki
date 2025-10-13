To make a custom enemy, create a folder called ``custom_enemies`` inside of your mod folder. In that newly created folder, create an INI file with any name you want.

Metadata for custom enemies are structured like this:

```ini
[enemy]
sprite=epic         // The name of the sprite that the enemy will use. This sprite is required in order for custom enemies to be loaded.
frame=1             // The frame number for the sprite. For intended behavior, ensure that the speed of your sprite is 0.
player_check=0      // Whether the game will prevent the enemy from spawning if you are playing as it.
```