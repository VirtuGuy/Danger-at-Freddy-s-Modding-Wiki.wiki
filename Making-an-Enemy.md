To make a custom enemy, create a folder called ``custom_enemies`` inside of your mod folder. In that newly created folder, create an INI file with any name you want.

Metadata for custom enemies are structured like this:

```ini
[enemy]
sprite=my_enemy         // The name of the sprite that the enemy will use.
frame=1                 // The frame number for the sprite.
player_check=0          // Whether the game will prevent the enemy from spawning if you are playing as it.
```

If the enemy sprite doesn't exist, the enemy will not be loaded. If you have the frame for the enemy set to a number that isn't 1, I'd suggest making sure that the sprite used has a speed of 0, or else you will get behavior that likely isn't intended.