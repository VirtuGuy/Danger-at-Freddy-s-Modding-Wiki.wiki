To make a custom character, create a folder called `custom_characters` inside of your mod folder. In that newly created folder, create an INI file with any name you want.

Metadata for custom enemies are structured like this:

```ini
[character]
name=my_character      // The name of your character.
price=50               // The price of your character.
sprite=my_character    // The name of the sprite that the character will use.
frame=0                // The frame number for the sprite.
show_eyes=0            // Whether to show eyes on the character.
```

If the character sprite doesn't exist, the character will not be loaded. If you have the frame for the character set to a number that isn't 1, I'd suggest making sure that the sprite used has a speed of 0, or else you will get behavior that likely isn't intended.