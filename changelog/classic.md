# 0.0.11a-launcher
## Additions
### World generation
**Caves**
- Added caves
- $`width * height * depth / 256 / 64`$ attempts are made to generate caves. This results in 256 attempts in this version.
- Caves can be anywhere between 0 and 149 blocks long.
  - The distribution of cave lengths is nearly uniform.
- Caves start at 2 blocks wide and increase in width up to 7 blocks.
  - They are half as tall as they are wide.
- Caves carve only through rock and can't carve through blocks that are at edge, top or bottom of the world.

### General
**GUI**
- Added a version number to the top left of the screen that currently reads "0.0.11a".
- The framerate and number of chunk updates now display below the version number instead of being sent to the game log.
  - If a frame takes longer than a second to render, it will always display as 0 fps and 0 chunk updates regardless of how many chunk updates there were.

**Font**
- Added support for text rendering.
- The font is contained in a new `default.gif` file.
- Only codepoints between U+0000 and U+00FF can be rendered. Attempting to render any other character results in a crash.
- Added text formatting, `26` (`&`) changes the color of the rest of the string based on the character after it.
  - The character `26` can never render because of this.
  - The game crashes if `26` is the last character of a string.

| Formatting code | Base color | Shadow color |
| :---: | :---: | :---: |
| `&0` | `#000000` | `#000000` |
| `&1` | `#0000BF` | `#00002F` |
| `&2` | `#00BF00` | `#002F00` |
| `&3` | `#00BFBF` | `#002F2F` |
| `&4` | `#BF0000` | `#2F0000` |
| `&5` | `#BF00BF` | `#2F002F` |
| `&6` | `#BFBF00` | `#2F2F00` |
| `&7` | `#BFBFBF` | `#2F2F2F` |
| `&8` | `#404040` | `#101010` |
| `&9` | `#4040FF` | `#10103F` |
| `&a` | `#40FF40` | `#103F10` |
| `&b` | `#40FFFF` | `#103F3F` |
| `&c` | `#FF4040` | `#3F1010` |
| `&d` | `#FF40FF` | `#3F103F` |
| `&e` | `#FFFF40` | `#3F3F10` |
| any other code | `#FFFFFF` | `#3F3F3F` |

- The font has the appearance of the Code page 437 character set.
- Characters `00`, `20` and `FF` are spaces with widths 1, 4 and 0 respectively.
- Characters `07`, `09`, `0C`, `12`, `13`, `16`, `18`, `19`, `7B` and `7C` (`•`, `○`, `♀`, `↕`, `‼`, `▬`, `↑`, `↓`, `{` and `¦`) have their width incorrectly set to 1.
- Characters `80` through `FF` have their width incorrectly set to 0.
- Neither the text formatting or any of the incorrect width or crash issues are observable in-game.

**Controls**
- Pressing `Y` now inverts the mouse Y axis.

**Applet support**
- The game can now be run from an applet. Doing so sets the game's resolution to 640x480.

**Multiplayer**
- Added unused multiplayer code.

## Changes
### Blocks
**bush**
- Texture changed.

### General
- Right-clicking now changes between destroying and placing modes.
- Left-clicking now destroys and places blocks based on the current edit mode.
- Solid blocks can no longer be placed inside the player or zombies. They can still be placed inside particles.
- Pressing `ESC` no longer closes the game and instead ungrabs the mouse.
- The game's resolution is now 854x480 instead of 1024x768. This is not the correct aspect ratio and as such the actual gameplay has a resolution of 640x480 with a 214 pixel wide light blue section to its right.
- Updated the `terrain.png`.
  - Removed the unused unbreakable, opaque and semi-transparent water, and lava textures.
  - Updated the bush texture.
- Changed fog density.
- The game window now has "Minecraft 0.0.11a" as its title.
- Changed all references of "RubyDung" to "Minecraft" in the code.
- Class files are now compiled using Java 5 instead of Java 6.
- Encountering a GL error now prints an error message into the log.
- Slightly optimized the particle engine and tesselator to not do useless calculations.

## Removals
### General
- Removed the `META-INF` folder and the `MANIFEST.MF`, `MOJANGCS.RSA`, and `MOJANGCS.SF` files.

# 0.0.12a_03-200018
## Additions
### Blocks
**unbreakable**
- Has an ID of `07`.
- Cannot be obtained.
- Despite its name it can be broken.

**water, lava**
- Have IDs of `08` and `0A`.
- They affect the physics of the player.
  - Zombies and particles are not affected.
  - The player can swim in both water and lava. Swimming in lava is slower.
  - Moving and falling is slowed when in water, even slower in lava.
  - If the player is inside water and lava at the same time, they're only affected by the water.
  - The check for whether the player is inside a liquid is imperfect in the positive X, Y and Z directions. This makes it possible to swim up when up against a +X +Z corner if there's liquid behind it.
    - It's also possible to be supported by just a ceiling corner, though getting to the correct Y level requires swimming up first.
  - The added vertical mobility makes it possible to reduce the player's height to 0 via float rounding. Having a height of 0 allows the player to effectively no-clip by walking in the seam between blocks.
- Can't be selected.
- Aren't solid, but do block light.
- Water has a spread speed of 8. Lava has a spread speed of 2.
- When ticked it attempts to spread with a depth of 0.
- The spreading algorithm is the following:
  - Attempts to spread downwards.
    - Replaces an ID `00` below with the liquid.
    - Water spreads until it reaches a different block type.
    - Lava can only spread 1 block downwards, if it does it immediately stops the spreading algorithm.
  - Attempts to spread horizontally from the ticked block or, if the water spread downwards, from the bottommost placed water.
    - If the depth is equal to the spread speed, stop.
    - Replaces horizontally adjacent ID `00`s with the liquid and restarts the spreading algorithm from them with a depth 1 higher.
  - If it couldn't spread at all, it turns into the corresponding calm liquid block.
- When water is updated by lava it turns to rock and when lava is updated by water it turns to rock.
- Their model is shifted 0.1 blocks downwards.
  - This causes z-fighting in certain scenarios.
- They are semi-transparent.
  - Doesn't trigger occlusion culling (unless the adjacent block is of the same liquid type).
  - They aren't back-face culled.
- The top face doesn't render if the block above is solid, resulting in an x-ray like effect.
- When the player is submerged in a liquid a fog effect renders. The fog is dark blue when in water and orange when in lava. The lava fog is denser.
- Can only be obtained via spreading from preexisting calmWater or calmLava, which can't be obtained outside of terrain generation. Cannot be obtained above Y 31.
  - water will briefly become unobtainable in 0.0.13a-launcher.★
  - lava above Y 21 will briefly become unobtainable in 0.0.13a-launcher.★
  - lava above Y 27 will become unobtainable in 0.0.13a-launcher.★

**calmWater, calmLava**
- Have IDs of `09` and `0B`.
- Have the same properties and render the same as their non-calm counterparts.
- Does nothing when ticked.
- When given a block update, if any of the horizontally adjacent blocks or the block below have ID `00`, it turns into its non-calm counterpart.
  - If it's at the edge or bottom of the world, it will always turns into its non-calm counterpart.
  - calmWater and calmLava can be downgraded to an earlier version to break or place an adjacent block without causing a block update.⬠
    - Doing this in any version other that rd-132211-launcher or rd-132328-launcher is extremely difficult, as rendering the liquid block crashes the game.
    - This can be used to create calmWater or calmLava next to or on top of ID `00`.⬟
    - This can be used to create calmWater at the world edge at non-ticking coordinates next to an unnatural block.⬟
    - calmWater can never generate on top of or below rock at the world edge due to caves not carving through edge blocks.
    - calmWater at the world edge always turns to water upon receiving a block update, but if it's one of the about 17% of blocks which are never random ticked it can never turn back into calmWater.
- When calmWater is updated by lava, it turns to rock. When calmLava is is updated by water, it turns to rock.
- Can initially only be obtained via terrain generation. Cannot be obtained above Y 31.
  - calmWater will briefly become unobtainable in 0.0.13a-launcher.★
  - calmLava above Y 21 will briefly become unobtainable in 0.0.13a-launcher.★
  - calmLava above Y 27 will become unobtainable in 0.0.13a-launcher.★

### Gameplay
**Block updates**
- Placing or breaking a block, a bush decaying, grass dying or spreading, and liquid spreading now triggers a block update for all adjacent blocks.
  - A liquid turning into its calm state and vice versa, and a liquid turning to rock do *not* trigger a block update.
- The only blocks currently affected by block updates are liquids.
  - calmWater and calmLava turn to water and lava respectively when updated if they are bordered at the side or bottom by a block with ID `00` or the world boundary.
  - Water and calmWater turn to rock when updated by lava.
  - Lava and calmLava turn to rock when updated by water.

**World boundary**
- Added a boundary to the bottom and sides of the world, which prevents the player and entities from going outside the world.
  - Respawning within 0.3 blocks of the world boundary causes the player to spawn standing inside it, where they'll stand at Y 73 until they move or respawn again. This has a 0.46820% chance of occuring.
  - Respawning within 0.3 blocks of the world corner and walking deeper into the boundary makes it possible to get stuck with no way out aside from respawning again. Spawning close enough to the corner has a 0.00054% chance of occuring.
  - The 10 zombies that spawn on world load also have a chance of spawning clipped outside the world.
  - If the width of the player's hitbox is reduced from float rounding errors, it's possible to spawn a zombie clipped inside the world border by pressing `G`.
  - If the height of the player's hitbox is reduced to 0 due to float rounding, it's possible to walk outside the world border.
  - If the width of the player's or zombie's hitbox is reduced to 0 due to float rounding, it's possible to fall below the world.
- Below the world and on its sides up to Y 30 the boundary has the appearance of the new `rock.png` texture tiled every block.
  - Because `rock.png` is identical to the unbreakable block texture, this makes it appear as if the world was encased with unbreakable blocks placed up to Y 29.
- Outside the world there is a plane of the `rock.png` texture at Y 30 up to 640 blocks outside the world.
  - This makes it appear as if there was a plane of unbreakable blocks on Y 29.
- Outside the world there is a plane of the `water.png` texture at Y 31.9 up to 640 blocks outside the world.
  - This is supposed to mimic a layer of water (or calmWater) at Y 30 and 31, but the water is missing its side texture.
- Faces on the outside of the world no longer render.
  - This is noticable on the top faces of blocks at Y 63.
  - As a direct result, the selected block type is no longer shown in the top right corner of the screen as it's being rendered at 0,-2,0. The bush is not affected.
- Zombies can no longer be practically removed by being below Y -100. This can now only happen if the zombie's width is reduced to 0 from float rounding, which would require immense RNG manipulation due to the random nature of zombies's movement.

**Controls**
- Pressing `N` regenerates the world, respawns the player and deletes all zombies.
  - With the addition of the world boundary, this is the only way to be in a world with less than 10 zombies.
- Pressing `F` cycles through render distances.
  - By default the entire world renders.
  - Other render distances include 128 blocks, 64 blocks and 32 blocks.
  - A chunk renders if the euclidian distance from its center to the player is less than the render distance.
  - Only blocks are affected by render distance. The world boundary, zombies, and particles render at any distance.

### General
**Loading screen**
- When loading or generating a level a dirt background (using the new `dirt.png` texture) is shown with 2 lines of text.
- When loading an existing level the lines read "Loading level" and "Reading.."
- When generating a new level the top line reads "Generating level" with the bottom cycling through "Raising..", "Carving..", "Watering.." and "Melting.." as the level is being generated.

**Miscellaneous**
- Added the "IT HAPPENED!" and "hoooly fuck" error messages to the `floodFillLiquids` method. They can never appear in normal gameplay.
- Readded the `META-INF` folder, which includes a `MANIFEST.MF` file.
- Added an unused `grass.png` texture.
- Added an unused `null` file.

## Changes
### Blocks
**grass**
- Now only has a 25% chance to spread or decay when ticked.

### World generation
- Majorly changed terrain generation.
  - Grass can no longer generate below Y 32.
    - This can result in patches of dirt generating.
  - The terrain now resembles as island. Terrain tends to be lower closer to the world edge.
  - Ground level is lower on average.
  - It's less varied when below Y 31.
  - calmWater now floods the world from the edges during terrain generation.
  - calmLava now generates inside lava pools.
    - 400 attempts are made to find ID `00` below Y 32, from which calmLava is flooded.
    - If calmWater floods a cave that tilts up, it is possible for calmLava to generate on top of calmWater. Which will be changed in the very next version.★
      - If either of the liquids is given space to spread it can turn into the non-calm state, allowing for any combination of lava or calmLava on top of water or calmWater.
      - This block combination can currently be only be destroyed by the water (or calmWater) being turned to rock from the side or bottom, the lava (or calmLava) being turned to rock from the side or top, or from the player placing a block inside one of the liquids.
- When the terrain is generated 2 strings are sent into the game log.
  - "LavaCount: " + number of succesful lava attempts
  - "Flood filled " + total number of calmWater and calmLava tiles placed + " tiles in " + time it took to flood fill *just calmWater* in milliseconds + " ms"
- Noise maps now use the same random instance as the rest of the level generator.

### Gameplay
**Movement physics**
- Changed the movement physics of the player. Zombies retain their old physics.
- Increased friction, reducing walking speed from 5.50964 m/s to 4.40529 m/s.
  - Jump walking is now slightly faster than walking at 4.43141 m/s.
- Changed the order of gravity and drag, which resulted in the jump height increasing from 1.23350 blocks to 1.68546 blocks.

**Random ticks**
- Doubled the number of random ticks in a game tick to 20,971.52
  - A given block ticks on average every 10 seconds.
- The coordinates of a randomly selected block are now determined by a single random number instead of 3.
- Blocks are not picked uniformly, instead each block has one of 10 possible probabilities to be picked.
  - Most notably about 17% of blocks are never random ticked.
    - That means that in those positions bushes never decay, grass never spreads from or dies, and liquids never spread from or turn into calm liquid.
    - calmWater and calmLava are only obtainable in these positions if they naturally generated there.

| Probability out of 2<sup>32</sup> | Average time between ticks | # of blocks |
| ---: | --- | :---: |
| 0 | N/A | 715264 |
| 256 | 40 s | 448512 |
| 512 | 20 s | 398592 |
| 768 | 13.33333 s | 395264 |
| 1024 | 10 s | 354816 |
| 1280 | 8 s | 383232 |
| 1536 | 6.66667 s | 373504 |
| 1792 | 5.71429 s | 432128 |
| 2048 | 5 s | 492544 |
| 2304 | 4.44444 s | 200448 |

### General
- The version number in the top left of the screen now reads "0.0.12a_03".
- Changed the game window title to "Minecraft 0.0.12a_03".
- Light depths now track the Y level of the last transparent block instead of the first light blocker.
  - The only noticable difference this makes is making zombies appear darker when clipped inside a block.
    - It is impossible to get zombies inside blocks in 0.0.11a-launcher, meaning this can only be observed by comparing to rd-161348-launcher or earlier.
- Halved the maximum number of chunks that can be rebuilt per frame to 4.
- When a chunk was last dirtied no longer affects rebuild order. The order is now based only on whether the chunk is within the player's field of view and the chunk's distance to the player.
- Chunk updates no longer contribute towards the number of chunk updates twice.
- Changed fog color from white to light blue.
- Optimized block selection code. Faces are only checked when they wouldn't be back-face culled.
- The code is now obfuscated.
- Updated the `terrain.png` to textures for unbreakable, water and lava.
  - Added an opaque water texture.

## Removals
### General
- The game can no longer be ran outside of an applet. As such the game's resolution is now always 640x480.
- `resourceName` + " -> " + `id` no longer gets sent to the game log when a new texture is loaded.
- Removed unused server code.

# 0.0.13a-launcher
## Additions
### Gameplay
**Pause screen**
- Pressing `ESC` or tabbing out now opens a pause screen instead of just releasing the mouse.
- The pause screen includes 4 buttons:
  - "Generate new level"
    - Generates a new level with the dimensions of 32x64x512 and removes all zombies.
	  - These world dimensions become discontinued in the next version.★
  - "Save level.."
    - Does nothing.
  - "Load level.."
    - Does nothing.
  - "Back to game"
    - Closes the pause screen.
- The text color does not correspond to any formatting code.
  - The color is `#E0E0E0` with its shadow being `#383838`.
  - When the button is hovered over the color changes to `#FFFFA0` with its shadow being `#3F3F28`.

### General
- The game can once again be ran outside an applet. It has a resolution of 864x480.
- Added game arguments. Launching the game with the `-fullscreen` argument opens the game in fullscreen mode.
- Added a thin black block selection outline.
- Added uncompiled `_LevelGen.java_` and `_NoiseMap.java_` files.
  - Include a slightly modified version of last version's terrain generator without water and lava generation.
  - `_LevelGen.java_` includes commented out lines of code which would make water (not calmWater) generate at the edge of the world without flooding.
- Added an unused improved Perlin noise implementation.
- Readded unused server code.

## Changes
### Blocks
**bush**
- Texture changed.
- The orientation of the rendered textures is now opposite of what it used to be.

**water, calmWater**
- Water now turns to rock when updated by calmLava.
  - This never happens as calmLava never sends out block updates.
- Made the water collision check stricter. The player is no longer considered as being in water if only the bottom or top 0.4 blocks of the hitbox collide with water.
  - Being supported by water through a positive ceiling corner due to collision check imperfection is no longer possible.
  - If the player's height is reduced to below 0.8 blocks, it becomes impossible to be inside water at certain Y levels.
  - If the player's height is reduced to below 0.4 blocks, the player is no longer considered as being in water when standing on the floor, making it possible to jump inside water.
  - It's no longer possible to use water to reduce the player's height to 0 using float rounding. Lava has to be used instead.
- The player now does a 0.69085 block jump when coming ashore.
  - When the shore is in the positive X or Z direction, the jump is only performed when the shore is at the same Y level as the water.
  - When the shore is in the negative X direction, the jump is also performed when the shore is above the water if the player's velocity in the Z direction is non-positive.
  - When the shore is in the negative Z direction, the jump is always performed, regardless of the shore's Y level.
  - With the new water collision check changes, it would otherwise be impossible to get ashore from water.
- Water, calmWater and the water texture past the world border no longer render behing the block placing preview.
- The underwater fog now renders based on 0.12 blocks above the player's eye level.
- The underwater fog is bluer than before.

**lava, calmLava**
- Lava now turns to rock when updated by calmWater.
  - This never happens as calmWater never sends out block updates.
- The player now does a 0.69085 block jump when coming ashore.
  - The check for when to jump has the same issues as for water.
- Lava is no longer semi-transparent.
- Slightly changed texture.
- The underlava fog now renders based on 0.12 blocks above the player's eye level.
- The underlava fog is now denser and red instead of orange.

### World generation
- Greatly simplified terrain generation.
- Added an "Eroding.." step between "Raising.." and "Carving..".
- The terrain now consists of 22 layers of rock, 10 layers of dirt and 1 layer of grass.
- Lowered the minimum Y level grass can generate on from Y 32 to Y 31.
  - This has no effect in this version due to the flat terrain generation.
- Caves still generate.
  - 64 caves generate in the new world size.
- Added water pools. $`width * height / 5000`$ attempts are made to find an ID `00` at Y 31 to flood fill calmWater from.
  - The number of attempts is 13 for the default world size and 3 for the new thin world size.
  - Water pools can never generate for the same reason as above.
- The "Flood filled " + count + " tiles in " + time + " ms" message is now shown first and only calmWater is counted towards the number of tiles.
- The number of attempts to generate lava pools is now dependand on world dimensions and is equal to $`width * height * depth / 10000`$. This results in a slight increase for the default world size from 400 to 419. The number of attempts on the new thin world size is 104.
- calmLava generating on top of calmWater now turns the water into rock.☆
- Because Y 31 always generates filled with dirt, calmWater can't generate. Discontinuing water and calmWater.☆⬠
- Because all layers between Y 22 and Y 31 always generates filled with dirt, calmLava can't generate above Y 21. Discontinuing lava and calmLava above Y 21.☆⬠

### Gameplay
**Random ticks**
- The number and distribution of random ticks depends on the world size.
  - The number of random ticks per game tick is still $`width * height * depth / 200`$.
  - Unless all dimensions are a power of 2, large sections of the world never get random ticked.
    - If all dimensions are 1 more than a power of 2 only 8 blocks ever get random ticked (less if one ore more of the dimensions is exactly 1).
- The newly possible 32x64x512 world has 5,242.88 random ticks per game tick and notably does not have any blocks that never tick.

| Probability out of 2<sup>32</sup> | Average time between ticks | # of blocks |
| ---: | --- | :---: |
| 3328 | 12.30769 s | 4608 |
| 3456 | 11.85185 s | 24576 |
| 3584 | 11.42857 s | 58368 |
| 3712 | 11.03448 s | 82944 |
| 3840 | 10.66667 s | 103936 |
| 3968 | 10.32258 s | 157696 |
| 4096 | 10 s | 178688 |
| 4224 | 9.69697 s | 131072 |
| 4352 | 9.41176 s | 125952 |
| 4480 | 9.14286 s | 117760 |
| 4608 | 8.88889 s | 54272 |
| 4736 | 8.64865 s | 7168 |
| 4864 | 8.42105 s | 1536 |

**Controls**
- Modified the player's movement physics.
  - Reverted jump height from 1.68546 blocks to 1.23350 blocks.
  - Increased swimming and sinking speed in water from 1.33333 m/s to 2.00000 m/s.
  - Decreased upwards swimming speed in water from 2.66667 m/s to 2.00000 m/s.
- Holding down the `SPACE`, `LMETA` or `LWIN` now makes the player jump only once.
  - Jumping into a liquid causes the player to not be able to swim until they let go of the jump button.
- Holding down `R` now makes the player respawn only once.
- Reduced player reach from 3 blocks to 2.5 blocks.

### General
**World boundary**
- The player and zombies can no longer spawn within a block of the world boundary to prevent spawning inside it.
  - If either the height or depth of the world is 1, it's possible to spawn anywhere between 0 and 1, which results in a 60% chance to spawn clipped inside the world border (84% if both dimensions are 1).
    - If both dimensions are 1 there is a 36% chance of spawning clipped inside the corner of the world.
  - If either the height or depth of the world is 0, it's possible to spawn anywhere between -1 and 1, which results in a 30% chance to spawn clipped 2 blocks inside the world border (51% if both dimensions are 0).
    - If both dimensions are 0 there is a 9% chance of spawning clipped inside a corner 2 blocks inside the world border.
- How far the `rock.png` and `water.png` textures stretch past the world border now depends on the height and width of the world. They render for 640 blocks, 5 times the height or 5 times the width of the world, whichever is smallest.
  - The textures are rendered in chunks with a width of 128 blocks, the world's height, or the world's width.
  - If the chunk width does not divide one of the world dimensions, texture misalighnments occur in the corresponding positive direction.
    - The floor at the bottom of the world extends past the world edge.
    - The water and ground levels start further from the world.
    - The textures extend further from the world than in the negative direction.
- Faces on the outside of the world once again render.
  - Faces of liquids only render above the world.
  - This fixes the bug that made selected block types not render in the top right of the screen.

**Save format**
- Changed the [save format](../save-formats/early-classic.md).
  - Worlds from previous versions are automatically converted upon loading.
    - Specifically worlds are assumed to use the [older save format](../save-formats/block-byte-array.md) if either the magic number is incorrect or the version number is greater than 1.
- World name and creator name are now saved. They are encoded using MUTF-8.
  - Newly generated world have the world name set to "A Nice World" and the creator set to "noname".
  - Worlds converted from previous versions have the world name set to "--" and the creator set to "unknown".⬠⬟
  - Attempting to load a string with invalid UTF-8 or a 4 byte character will crash the game.
  - Loading a string with an overlong encoding will convert it to its regular encoding.
  - Loading a string containing `00` will convert it to `C0 80`.
- The create time of the world is now saved.
  - Worlds converted from previous versions have the create time set to 1970-01-01 00:00:00.000.
- Added support for different world sizes.
  - Worlds generated when no level.dat is found have their world size set to 256x64x256.
  - Worlds generated by the "Generate new level" button have their world size set to 32x64x512.
  - Worlds converted from previous versions have their world size set to 256x64x256.
  - Attempting to load a world with a negative world dimension crashes the game.
- The level.dat of a 256x64x256 world is now too long to be able to be safely downgraded and updated back. Making creating invalid liquid block configurations via downgrading no longer possible in those worlds.⬠
- Downgrading worlds with this save format into earlier versions makes the header be interpreted as block IDs, which can subsequently be modified. This gives rise to many possibilities and is known as [header editing].⬠⬟

**Miscellaneous**
- The version number in the top left of the screen now reads "0.0.13a".
- Changed the game window title to "Minecraft 0.0.13a".
- Increased the maximum render distance from 1000 blocks to 1024 blocks.
- Changed the lighting of the selected block type shown in the top right corner.
- Running the game in an applet no longer forces the game to have a resoltion of 640x480. It will instead have resolution equal to the dimensions of the applet.
- The code is no longer obfuscated.

## Removals
### Gameplay
- Pressing `N` no longer generates a new world.

### General
- Removed the `META-INF` folder and the `MANIFEST.MF` file.
- Removed the unused `null` file.

# 0.0.13a_03
## Additions
### Gameplay
- Added online level saving.

### General
**Graphics**
- Added a progress bar to the loading screen.
  - The progress bar for "Watering.." does not progress for water being flooded from the edges of the world.
  - The progress bar for "Watering.." and "Melting.." only updates every 100 placing attempts, resulting in a choppy appearance.

**Applet**
- Added the `username`, `sessionid`, `loadmap_user` and `loadmap_id` parameters to the applet.
  - It is impossible to know what username restrictions the game had at the time.
  - The username can be set to any UTF-8 string up to 65,535 bytes in length that consists of the following character codepoints: U+0001-U+0008, U+000B, U+000E-U+D7FF, U+E000-U+FFFF.
  - The username can't begin or end with a character with a codepoint of U+0020 or less.
- If the username and sessionid are specified, newly created worlds will use it in place of "noname" for the creator. If it isn't specified newly created worlds will have their creator set to "anonymous" instead.
  - This increases the possibilities of header editing.⬟
- If both the loadmap_user and loadmap_id parameters are specified, the level saved at `http://` + host address + `/level/load.html?id=` + loadmap_id + `&user=` + loadmap_user will be automatically loaded.
  - If the level does not have the magic or version numbers set to the correct values, the game will crash.

**Miscellaneous**
- Readded the `META-INF` folder and the `MANIFEST.MF` file.
- Readded the unused `null` file.

## Changes
### Mobs
**Zombie**
- Zombies no longer spawn when loading into a world.

### Gameplay
**Game menu**
- The pause menu is now called "Game menu", which is rendered above the buttons.
- Pressing the "Generate new level" button now generates a 256x64x256 world instead of a 32x64x512 world.☆
- Opening the game menu now darkens the rest of the screen more.
- The "Save level.." and "Load level.." buttons are now disabled if the username isn't specified, which makes them darker.
- The "Save level.." and "Load level.." buttons now open new "Save level" and "Load level" screens if the username is specified.
  - There are 5 buttons, 1 for each save slot, and a "Cancel" button.
    - By default the 5 level buttons say "---", but don't render.
  - Pressing the "Cancel" button brings the player back to the game menu.
    - This creates duplicate versions of the game menu buttons. This is unobservable, as the buttons exactly overlap each other. Can lead to performance drops or an eventual crash if this is repeated many times.
  - The game creates a new thread to get the list of saved levels from `http://` + host address + `/listmaps.jsp?user=` + username.
    - While the list is being obtained, the screen says "Getting level list..".
    - If the list could not be obtained, the screen says "Failed to load levels".
    - If the website could be reached, but the number of levels is less than 5, the screen will display the message that was in place of the first level name.
      - This likely served as an error message for if online level saving was disabled.
    - When the list is obtained, the 5 level buttons are set to display the level names and render.
      - If a level isn't saved, the button likely displays "-", though this is controlled server-side.
      - On the load level screen, buttons with "-" are disabled and can't be pressed.
- Pressing a level button on the save level screen opens a new "Enter level name:" screen.
  - The screen contains a text box as well as "Save" and "Cancel" buttons.
  - Pressing the "Cancel" button brings the player back to the save level screen.
    - Going back to the save level screen adds 5 level buttons and the "Cancel" button even though they already exist. Visually this makes the level buttons say "---", though if a level name is long enough, parts of it will be visible at the sides.
	  - The name of the level has to be at least 203 pixels wide to be visible unless a character with an incorrect width is near the end of the name, it which case it can be slighly shorter while staying visible.
  - The following characters can be used in the level name: `20`-`23`, `25`, `27`-`3A`, `3C`-`3F`, `41`-`5B`, `5D`, `5F`, `61`-`7B` and `7D` (` `, `!`, `"`, `#`, `%`, `'`, `(`, `)`, `*`, `+`, `,`, `-`, `.`, `/`, digits, `:`, `<`, `=`, `>`, `?`, latin capital letters, `[`, `]`, `_`, latin small letters, `{` and `}`).
    - This is the first time that the issue with `7B` (`{`) having its width incorrectly set to 1 can be observed.
  - Pressing `BACK` deletes the character that was entered last.
  - At the end of the name an additonal `_` is rendered for 6 ticks, not rendered for 6 ticks, and then rendered again.
    - Due to integer overflow, after 2^31 ticks the `_` is not rendered for only 5 ticks.
    - Due to java rounding towards 0, after 2^32 ticks, the `_` is rendered for 11 ticks.
  - If the level name does not have at least 2 characters after being trimmed (removing all characters `20` and below from the start and end of the string), the "Save" button is disabled and can't be pressed.
  - Pressing the "Save" button trims all whitespace (characters `20` and below) from the start and end of the name and saves the level in that slot with that name.
  - While the level is being saved a loading screen with "Saving level" is shown.
    - The status cycles through "Compressing..", "Connecting.." and "Saving..".
  - The game attempts to connect to `http://` + host address + `/level/save.html`, where it sends the username, sessionid, level name, slot id, the length of the compressed level and finally the level itself.
  - If the game doesn't read "ok" from the server, the status is set to "Failed: " + error message.
  - If an exception occurs at any point in the saving process, the status is set to "Failed!".
- Pressing a level button on the load level screen, the game attempts to load the level.
  - While the level is being loaded a loading screen with "Loading level" is shown.
    - The status cycles through "Connecting.." and "Loading..".
  - The game attempts to connect to `http://` + host address + `/level/load.html?id=` + slot id + `&user=` + username.
  - If the game reads "ok" from the server, the level is loaded from the server.
    - If the level does not have the correct magic or version number set, the loading no level will be loaded and the player will be respawned in the previously loaded world.
    - The loading screen is the same as when loading the level from file.
  - If the game doesn't read "ok" from the server, the status is set to "Failed: " + error message.
  - If an exception occurs at any point in the loading process, the status is set to "Failed!"

### World generation
- Terrain generation is no longer flat.
  - calmWater can once again generates from flooding from the world edge and from water pools, once again making water and calmWater obtainable without the use of header editing.☆⬠
    - This once again makes it possible to downgrade calmWater to before 0.0.12a_03-200018 to obtain invalid block configurations.⬟
  - calmLava can once again generate above Y 21. This only recontinues lava and calmLava between Y 22 and Y 27, lava and calmLava between Y 28 and Y 31 are still discontinued.☆⬠
  - Grass can now generate at Y 31, recontinuing calmWater at the world border at non-ticking coordinates adjacent to grass.
    - The minimum Y level grass could generate at was lowered in 0.0.13a-launcher, but it never came into effect due to the flat terrain.
- Now uses improved perlin noise.
- Added a "Soiling.." step between "Eroding.." and "Carving..".
- Rock now always generates 2 blocks below the surface.
- Increased the number of attempts to generate water pools from $`width * height / 5000`$ to $`width * height / 200`$.
- Water pools can now generate anywhere between Y 29 and Y 31 instead of only at Y 31.
- Lowered the maximum Y level lava pools can generate at to Y 27 instead of Y 31.

### General
**World boundary**
- The `rock.png` and `water.png` textures now render for 2048 blocks.
  - If either the world width or height is 0, the game now crashes.
  - If the smaller of the world width or height is smaller than 128 and not a power of 2, it renders slightly further.
    - It renders up to $`2048 / s`$ blocks out, where $`s`$ is the size of the chunk in which the texture is rendered. If the size doesn't divide 2048, it renders to the lowest multiple of the size that is larger.

**Miscellaneous**
- The version number in the top left of the screen now reads "0.0.13a_03".
- Changed the game window title to "Minecraft 0.0.13a_03".
- The level loading screen is now darker.
- Chunks are no longer rendered if they're empty, or if all faces inside it are culled.

## Removals
### General
- The game can no longer be ran outside an applet.
- Removed the `-fullscreen` game argument.
- Removed unused server code.
- Removed the unused `_LevelGen.java_` and `_NoiseMap.java_` files.

# 0.0.13a_03-launcher
## Additions
### General
- Added SHA1 digests of all class files to `MANIFEST.MF`.
- Added the `MOJANGCS.RSA` and `MOJANGCS.SF` files to the `META-INF` folder.

# 0.0.14a_08
## Additions
### Blocks
**sand, gravel**
- Have IDs of `0C` and `0D`.
- Can be selected by pressing `8` and `9`.
- Attempt to fall when placed or when given a block update.
- When falling it instantly swaps with the lowest `00` ID block directly below it.
- Block swapping sends block updates at both blocks.
  - If the the JVM thread stack size is set low enough and enough block updates are chained, it's possible to trigger a `StackOverflowError`. If the level was automatically saved during a crash this would allow for sand or gravel above block ID `00`, but starting in this version the level is no longer saved when the game is ran from an applet, which is currently the only way to run the game.
- Rarely when a cave is carved directly below the surface they can generate above block ID `00`.
  - Gravel that is both above and below block ID `00` will become discontinued in the next version.★
  - Since liquids turning to rock don't currently send block updates, downgrading gravel above block ID `00` below water or calmWater to this version makes it possible to create gravel above block ID `00` below rock.⬟
- sand in certain positions or block configurations will briefly become discontinued in 0.0.19a_04. For example sand above Y 31 or 2 sand blocks in the same column.★
- By downgrading to earlier versions the block below can be broken to create sand or gravel above block ID `00`. Similarly, this can be used to make grass grow somewhere below floating sand or gravel, or below Y 15 at least 3 blocks below a rign of goldOre, ironOre, coalOre, or floating sand or gravel.⬟⬠
  - Downgrading to 0.0.13a-launcher or later creates many invalid block IDs, which can crash the game when loaded in a number of ways.
- Can now be obtained without the use of header editing.⬠

**goldOre, ironOre, coalOre**
- Have IDs of `0E`, `0F` and `10`.
- Can only be obtained from natural generation.
- If downgraded to 0.0.13a_03-launcher or before, grass can grow somewhere below it, or below Y 15 at least 3 blocks below a ring of goldOre, ironOre, coalOre, or floating sand or gravel.⬟⬠
  - Downgrading to 0.0.13a-launcher or later creates many invalid block IDs, which can crash the game when loaded in a number of ways.
- Can now be obtained on newly generated worlds without the use of header editing.⬠
  - They can only be obtained in certain quantities and not at the edges, bottom or top of the world.

**treeTrunk**
- Has an ID of `11`.
- Can be selected by pressing `6`.
- Can now be obtained without the use of header editing.⬠

**leaves**
- Have an ID of `12`.
- Can be selected by pressing `7`.
- Does not block light or occlude neighboring faces.
- Can now be obtained without the use of header editing.⬠

### Gameplay
**Generate new level screen**
- Pressing the "Generate new level" button in the game menu now opens a new screen instead of immediately generating a new world.
- The generate new level screen includes 4 buttons:
  - "Small"
    - Generates a new 128x64x128 world.
  - "Normal"
    - Generates a new 256x64x256 world.
  - "Huge"
    - Generates a new 512x64x512 world.
  - "Cancel"
    - Returns the player to the game menu.

**Scheduled ticks**
- Added scheduled ticks.
- Scheduled ticks are executed whenever the level tick count is a multiple of 5.
  - If the block at that location is still the same ID and the ID is positive, the block is ticked.
  - Scheduled ticks are executed every 5 ticks except for when the tick count overflows when the next scheduled ticks takes 6 ticks instead.
- When water or lava are placed, a scheduled tick is added.
- When calmWater or calmLava are given a block update when they could spread, they now add a scheduled tick in addition to turning to their non-calm counterpart.
- Changed liquid spreading to use scheduled ticks.
  - Water and lava first try to start spreading downwards like before. Water spreads as far down as it can, while lava spreads at most 1 block down.
  - They then attempt to spread horizontally (lava only does so if it couldn't spread downwards.
  - Water and lava now only spread a maximum of 1 block, instead of 8 and 2 respectively.
  - When a liquid succesfully spreads scheduled ticks are added for both the source and all newly added blocks.
- Water and lava now spread at the same rate.
- Scheduled ticks don't save to file. Saving and reopening the world briefly pauses liquid spreading until the liquid is random ticked or given a block update.

### General
- Added clouds and a skybox.
  - The cloud texture is stored in a new `clouds.png` file.
  - The skybox color is `#80CCFF`.
  - The clouds render 2 blocks above the world. The skybox renders 10 blocks above the world. They render in 512x512 block chunks up to 2048 blocks away from the world.
    - If either the height or width of the world isn't a multiple of 512, they can render up to 511 blocks further in the respective positive direction.
  - Clouds move towards negative X at a rate of 0.6 m/s.
  - Pixels in the clouds are 8 blocks across.
- Added an unused `tallterrain.png` file.
  - Is the `terrain.png` from the previous version if the textures were stacked vertically instead of in a 16x16 matrix and all textures after the first 32 were set to be completely white.


## Changes
### Blocks
**stoneBrick**
- Texture changed.

**wood**
- Texture changed.

### World generation
- Changed terrain generation.
- The soil layer is no longer always 2 blocks thick. It now ranges from 0 to 12 blocks thick.
  - The layer is 4 blocks thick with some variance added. The maximum amount of variance depends on the X,Z coordinates modulo 128. Some coordinates always have a layer of 4 soil.
  - Unless the terrain is below water, the layer is always at least 1 block thick, as the topmost block is converted to soil.
- Grass no longer gets placed in the "Soiling.." phase.
- Decreased maximum cave length from 150 to 149 blocks.
  - The lengths now follow a triangular distribution centered on 75 instead of being nearly uniform.
- Ores are now generated as part of the "Carving.." phase.
  - The progress bar is evenly split between carving caves, placing coalOre, placing ironOre and placing goldOre.
  - Each type of ore has rarity value, which controls how many veins are generated and how long and wide they are.
    - coalOre has a rarity of 90, ironOre has a rarity of 70, and goldOre has a rarity of 50.
  - Ore veins are generated using the same algorithm as caves.
    - $`width * height * depth / 256 / 64 * rarity / 100`$ veins are generated.
    - coalOre veins are between 0 and 134 blocks long, ironOre veins are between 0 and 104 blocks long and goldOre veins are between 0 and 74 blocks long.
    - The radius of a vein gradually increases from 1 to $`1 + rarity / 100`$ blocks.
    - Ores can replace any rock that is not at the bottom, edge or top of the world.
- Added the "Growing.." and "Planting.." phases after the "Melting.." phase.
  - During the "Growing.." phase all topmost blocks except liquids get replaced with grass, sand or gravel.
    - On average roughly 22% of blocks at Y 31 or below are turned to gravel and roughly 42.5% of blocks at Y 31 or below are turned to sand.
    - The exact chance of block turning to gravel or sand depends on the X,Y coordinates. Not all coordinates have a chance to turn to sand or gravel.
  - During the "Planting.." phase trees are planted.
    - $`width * height / 4000`$ centers for generating groups of trees from are randomly chosen.
	- From every center the following is done 20 times:
	  - Starting from the center 20 steps of a random walk are performed.
	  - Each step moves moves the coordinates up to 5 blocks away in any direction with a triangular distribution.
	  - After every step a random height of 4 or 5 blocks is chosen.
	  - If the location isn't obstructed, is above grass a tree is placed.
	    - The tree is placed atop the grass and the grass is replaced with dirt.
	    - A tree consists of 4 (or 5) treeTrunks on top of each other and a crown, which is a 3x3x3 cube of leaves centered on the top treeTrunk with the 4 top corners removed.
		- A location is considered unobstructed if all blocks within 1 block (2 blocks for levels with the crown) of the tree horizontally are block ID `00`.
- The game now prints "New improvednoise!" into the console every time an improved noise object is created. This happens 96 times every time a new world is generated.
  - 40 times in the "Raising.." phase.
  - 32 times in the "Eroding.." phase.
  - 8 times in the "Soiling.." phase.
  - 16 times in the "Growing.." phase.
    - This is after the flood filled and lava count strings are printed to the log.

### Gameplay
**Random ticks**
- Changed how blocks are chosen to be random ticked. All blocks are now chosen with equal probability on the natural world sizes.
  - This makes it possible to obtain calmWater and calmLava in unnatural locations and configurations in positions that used to not receive random ticks.⬠

**Controls**
- Pressing `RETURN` no longer saves the level and instead saves the player's position and horizontal camera angle as their spawn point and respawns them there. Pressing `R` now respawns the player at the spawn point.
  - When generating a new world or when updating a world from 0.0.13a_03-launcher or before a random spawnpoint will be set.
    - 10,000 attempts to find a valid spawn point are made.
	- Spawn points cannot be chosen within a quarter of the relevant dimension of the world edge.
	- A Spawn point is considered valid if the highest block (not counting block ID `00` and liquids) is at half the world depth of higher.
	- If all 10,000 attempts fail, the spawn point will be set at Y -100 at the X,Z coordinates of the 10,001st attempt.
    - More accurately a random spawnpoint is set if the spawn point is set to 0,0,0, which is also possible by using float rounding to reduce hitbox width to 0 or by using [header editing].
	- Attempting to find a new spawnpoint of a world whose width or height is less than 2 crashes the game.
  - If the spawn point is inside a solid block, the player will spawn above it in a free location.
    - If the spawn point is outside the world, this will softlock the game as it tries to find a free location that doesn't exist.
  - If the spawn point is below the world, the player will spawn at 0,0,0. Attempting to respawn resets the player's pitch, sets the player's yaw to rotSpawn, and resets all velocity, but it doesn't change the player's position.
  - Jumping in the same tick as respawning makes it possible to jump from the spawn point even if it was midair. This makes it possible to get a spawn point very high above the world.
    - The highest obtainable Y level is 16,777,216. Any higher and player jumping is not fast enough to overcome floating point imprecision.
  - By changing the player's height to 0 using float rounding it's possible to set the spawn point to be outside the world up to 4,194,304 blocks from 0,0 at any Y level between 1 and 1 more than the level depth.
    - Setting the spawn point outside the world softlocks the game and as such cannot be saved.
  - By changing the player's width to 0 using float rounding it's possible to fall below the world and set the spawn point to be as low as -67,108,864.
    - Due to floating point imprecision not all Y values are possible.
	  - Values not representable as a float aren't obtainable.
	  - ySpawn equal to -16777215 or -33554432 is unobtainable.
- Pressing `G` no longer spawns zombies if there are at least 256 entities in the world already.
  - The player and particles are not saved to the entities list and as such don't prohibit zombie spawning.
- bush is now selected by pressing `5` instead of `6`.
- The mouse wheel can now be used to scroll through the list of placeable blocks.
- Pressing the mouse wheel can now be used to select the block type that the player is facing.
  - Only works on blocks that can normally be selected.
  - Attempting to select grass selects dirt instead.
- Holding down left-click now places/breaks blocks at a rate of 4 per second.
  - Holding down left-click while closing a menu causes the player to not place/break blocks at first. If the button is held down for 10005 ticks (8 minutes and 20.25 seconds) blocks will start being placed/mined again.
- Block faces can no longer be selected if the face is occlusion culled.
  - This makes it impossible to have the block placement preview be inside a solid block. It can still appear inside a bush or leaves, though the block can't actually be placed.
- Jumping into a liquid no longer prohibits the player from swimming until they let go of the jump button.

**Miscellaneous**
- Whenever a block at the world edge between the ground and water levels (at Y 30 or Y 31 on the default world sizes) is to be replaced with block ID `00` it's replaced by water instead, discontinuing block ID `00` at those locations.☆
  - This also makes it possible to obtain water or calmWater in worlds generated before 0.0.12a_03-200018 or in 0.0.13a-launcher without the use of header editing.

### General
**Save format**
- Changed the [save format](../save-formats/serialized-level.md).
- The level is now saved using [Java's Serializable interface](https://docs.oracle.com/javase/6/docs/platform/serialization/spec/protocol.html).
- A list of entities is now saved, though only zombies can be added to it.
  - Zombies currently have no makeStepSoundField, updating them past 0.0.22a_05 when it was added defaults its value to false, which isn't normally possible.★
- Spawn position and rotation is now saved.
- The total tick count is now saved.
- Width, height and depth are now stored as ints instead of shorts, increasing the maximum theoretical dimension from 32,767 to 2,147,483,647.
- The world name and creator fields now support strings theoretically up to 2,147,483,645 bytes long instead of only 65,535 bytes long.
  - Long name creator can be obtained by creating a new world while having the username and sessionid applet parameters set.
- The new save format adds many new possibilities for [header editing].⬠⬟
- Updating a level from the [previous save format](../save-formats/early-classic.md) prints "Version is 1!" into the log.
- Loading a world with a null blocks field throws a RuntimeException with the message "The level is corrupt!".
- If there is a crash during loading, if the magic number is corrupted, or if the version number is greater than 2 a new world is generated.
- If the game were ran outside an applet, a crash during the loading process would cause the file to be read again as if it was using the [first save format](../save-formats/block-byte-array.md).

**Rendering**
- Render distance now affectes all rendering, not just chunks.
- Lower render distance now makes fog appear closer.
- Changed possible render distances from "unlimited", 128, 64 and 32 blocks to 1024, 256, 64 and 16 blocks.
- Changed how chunks are handled when one of the world dimensions is not a multiple of 16.
  - Chunks that would be smaller than 16x16x16 no longer render.
  - Invalid block IDs don't crash the game if they aren't rendered.
  - Blocks with ID `80`-`FF` still crash the game if an adjacent block is rendered.
- The ground and water levels of the `rock.png` and `water.png` textures outside the world now depend on the level depth. `rock.png` and `water.png` render 2 and 0.1 blocks below half the depth respectively.
- The `rock.png` texture below and outside the world is now darker.
- Solid blocks now render all their faces if they are within 0.1 blocks of the camera.
  - This is to prevent x-raying using the newly added sand or gravel.
- Fog at rendering layer 0 is now linear instead of exponential.

**Miscellaneous**
- The version number in the top left of the screen now reads "0.0.14a_08".
- Changed the game window title to "Minecraft 0.0.14a_08".
- When running the game from an applet levels are no longer loaded from file and the level is no longer automatically saved when the game is closed.
  - Since the game can only be ran from an applet, level saving and loading can now only be done online.
- Changed how mouse movement is handled.
- Most menus now clear their buttons when loaded.
  - This change only affects the game menu, which generated duplicate buttons when going back to it. This was not practically observable due to the buttons overlapping each other.
  - The save and load level screens do not clear their buttons, despite the save level screen being the only menu where the issue is easily observable.
- With the save format changes, the code is now partially unobfuscated.
- Added an unused cloud texture, duplicate dirt and grass side textures, and a 2nd duplicate grass top texture to `texture.png`.
- Updated the `MANIFEST.MF` file.
- Replaced the `MOJANGCS.RSA` and `MOJANGCS.SF` files with the `MOJANG_C.DSA` and `MOJANG_C.SF` files.

# 0.0.15a-05311904
## Additions
### Entities
**NetworkPlayer**
- Used for representing other players when on a server.
- Have the same appearance as size as zombies.
- Unlike zombies, they have a heightOffset of 1.62, the same as the player.

### Gameplay
- When the game is launched it will now attempt to connect to a server at `79.136.77.240:5565`.
  - The corresponding server version was never released to the public.
  - If the connection fails, the game can be played in singleplayer as before.
  - Worlds can still be saved while connected to the server.
    - This could be used to obtain the NetworkPlayer entity if the server were archived.
  - There are currently no protections against loading or generating a world while connected to the server, which can result in massive desync.
    - This could be used to obtain discontinued block configurations if the server were archived.
- The client and server communicate with each other using [packets](../server-protocols/early-multiplayer-test.md).
  - The length of a packet, which is used for checking whether the client has received the entire packet, errouneously does not include the length of strings, which can cause a BufferUnderflowException.
  - Using this client to connect to classic server 1.2 makes it possible place otherwise unplaceable blocks via [protocol mismatch](../complex-methods/protocol-mismatch.md).★
- The position of players is represented correctly in packets only if the player is within 1024 blocks of 0,0,0 in any direction.
- The position of a block is represented correctly in packets only if the all its coordinates are at most 32,767.
- The "Generate new level...", "Save level..", and "Load level.." buttons can still be pressed when connected to a server.
  - Generating or loading a level results in client server desync.

## Changes
### Blocks
**wood**
- Texture slightly changed.

**water, calmWater**
- Now send a block update when converted to rock.⬠
- The top face now renders even if the block above is solid.
  - It doesn't render if the water is not at the world edge and the 4 blocks horizontally adjacent to the solid block are not block ID `00`.

**lava, calmLava**
- Now send a block update when converted to rock.
- Now appear brighter and their brightness does not depend on skylight.
- Scheduled ticks now have to be processed 6 times for lava to flow 1 block, making lava about 6 times slower.
  - If the lava is random ticked before the scheduled tick takes effect it can spread slightly faster.
- The player is no longer considered as being in lava if only the bottom or top 0.4 blocks of the hitbox collide with lava, the same as with water.
- The top face now renders even if the block above is solid.
  - It doesn't render if the water is not at the world edge and the 4 blocks horizontally adjacent to the solid block are not block ID `00`.

**sand**
- Texture changed.

**gravel**
- Texture changed.

**treeTrunk**
- Texture changed.

### Entities
**Particle**
- The gravity of particles created from leaves is now only 0.4 times that of other particles.
- Changed its serialVersionUID.

**Zombie**
- Zombies no longer swing their head around.

### World generation
- Gravel can now generate only below water or calmWater.
  - This discontinues gravel above and below block ID `00`.☆
  - If gravel above block ID `00` below water or calmWater is downgraded to 0.0.14a_08, it's possible to obtain gravel above block ID `00` below rock.⬟
- Trees can now be 6 blocks tall.
- Changed the appearance of tree crowns.
  - Tree crowns are now 4 blocks tall instead of 3.
  - The bottom 2 layers of the tree crown now extends out to 2 blocks.
    - This makes it possible for leaves to generate next to blocks. In particular it is now theoretically possible for a leaves block to generate next to sand that is above block ID `00`, thus making this block combination no longer require downgrading.⬠
  - The leaves at the corners of the bottom 3 layers now only have a 50% chance of generating each.
- "New improvednoise!" is no longer printed 96 times every time a new world is generated.

### General
- The version number in the top left of the screen now reads "0.0.15a".
- Changed the game window title to "Minecraft 0.0.15a".
- Holding down the left-click button while clicking into an unfocused game now no longer places/mines blocks automatically until the button is held for over 10005 ticks.
- The bottom face of blocks is now darker than the top face.
- Blocks and entities in the darkness are now slightly lighter.
- The fog is now slightly bluer.
- Fog now renders twice as close than it did before. Possible render distances are now 512, 128, 32, and 8 blocks instead of 1024, 256, 64, and 16 blocks.
- Changed the appearance of fog when under inside a liquid. The water surface now appears almost opaque when underwater.
- Updated the `terrain.png`.
  - Replaced one of the unused grass top textures, the unused grass side, dirt and cloud textures, and 4 placeholder textures with a subtely modified version of the placeholder texture.
- Despite being compiled in Java 5, the method for sending packets to the server calls `java.util.Arrays`'s `copyOf` method when sending a byte array, which wasn't added to the standard library until Java 6.
  - Since none of the packets sent by the client contain a byte array, `copyOf` is never called.
- Updated the contents of the `META-INF` folder.

# 0.0.16a_02-081047
## Additions
### Gameplay
**Chat**
- Opened by pressing `T`.
- Pressing `ESC` closes the chat.
- The following characters can be entered into the chat: `20`-`23`, `25`, `27`-`3A`, `3C`-`3F`, `41`-`5B`, `5D`, `5F`, `61`-`7B` and `7D` (` `, `!`, `"`, `#`, `%`, `'`, `(`, `)`, `*`, `+`, `,`, `-`, `.`, `/`, digits, `:`, `<`, `=`, `>`, `?`, latin capital letters, `[`, `]`, `_`, latin small letters, `{` and `}`).
  - These are the same restriction as in the "Enter level name:" screen.
- Chat messages can't have more than 64 characters.
- At the end of the message an additional `_` is flashed the same as in the "Enter level name:" screen.
- Pressing `BACK` deletes the character that was entered last.
- Pressing `RETURN` trims the chat message and sends it to the server if it's at least 1 character long.
- Chat messages disappear after 10 seconds or if there are 8 newer messages.
- System messages are prepended by "&e", making them yellow.

**Error screen**
- Has a title and message on a red background.
- When the player is kicked from a server, an error screen with the title "Connection lost" as well as another message shows up.
- When an exception occurs when reading packets from the server, an error screen with the title "Disconnected!" and the message "You've lost connection to the server" shows up.
- When an exception occurs, an error screen with the title "Client error" and the message "The game broke ! \[" + exception + "]" shows up.

## Changes
### Entities
**NetworkPlayer**
- The player's username now renders above them.
  - The name's color is `#FFFFFF` unless it's "Notch" (case-insensitive) in which case it's `#FFFF00`.
  - The username doesn't render if the entity is off-screen, even if the username would've been partially on-screen.
- Added a move queue.
  - Every time a movement packet is received from the server, 2 player moves are added to the move queue to interpolate movement.
  - Every tick 1 player move from the move queue is executed.
  - If the move queue gets too long, the game will execute up to 5 player moves per tick until the move queue contains less than 10 entries.
- Greatly changed the fields inside the NetworkPlayer class. 
  - Added the "minecraft" field, which cannot be serialized unless it's null. It being null causes a NullPointerException during rendering.
    - Due to this change, saving worlds while being connected to a server is now only possible if no other players are online.
- They are no longer animated when stationary.
- The body now has a separate yaw from the head.
  - They can differ by a maximum of 75 degrees.
- Rotation is now interpolated.
- The head can now tilt up and down.

**Entity**
- Renamed the "xRotI" and "yRotI" fields to "xRotO" and "yRotO".

### Gameplay
**Online level saving**
- Level names are now limited to 64 characters.
- The host address no longer includes the port if the port is unset.

**Multiplayer**
- The client will no longer attempt to join a server at `79.136.77.240:5565` every time the game is launched. Instead the client will only attempt to join a server if the applet has the `server` and `port` parameters set.
  - If the client fails to connect to the server an error screen with "Failed to connect" and "You failed to connect to the server. It's probably down!" appears.
- Changed the [server protocol](../server-protocols/classic.md).
  - It's no longer possible to cause [protocol mismatch] by connecting to classic server 1.2.☆
- Added protocol version numbers, this version has the PVN of 3.
- Added server names and the motd. They are now displayed on the loading screen instead of "Connecting to the server.." and "Loading level..".
- Added several different player movement packets.
- Added a chat message packet.
- Added a kick message packet.
- Clients now send any unsent packets when disconnecting from the server.
- An exception when writing packets now disconnects the client from the server.
- The order of reading and writing packets within a tick swapped. Clients now send packets after reading incoming packets.
- When joining a server the order of the xRot and yRot in the initial new player packet sent to the client is read incorrectly, causing the player to not look horizontally if the rotSpawn is not 0.0.
  - This makes it possible for xRot to be temporarily below -90.0 or above 90.0.
- When another player disconnects from the server, their associated NetworkPlayer is now properly removed. Previously it was only removed from the main entities list.
- The player action packet is now only sent if the block was actually broken/placed client-side.
- Pressing `G` no longer spawns zombies when on a server.
- Receiving a block change packet (`06`) from the server causing block updates, but does not cause sand or gravel to fall. Combining this with server-client desync, which is most easily done by loading or generating a world while on a server, allows for sand or gravel above block ID `00`.★
  - Since it still causes block updates, this cannot be used to get multiple floating blocks of sand or gravel adjacent to one another.

### General
- The version number in the top left of the screen now reads "0.0.16a_02".
- Changed the game window title to "Minecraft 0.0.16a_02".
- Camera rotation is now interpolated.
- Changed the fog.
- Added an unused `copyBlocks` method to the `com.mojang.minecraft.level.Level` class, which calls `java.util.Arrays`'s `copyOf` method.
  - This is notable due to the game being compiled in Java 5 and the `copyOf` method not being added to the standard library until Java 6.
  - Just like the first instance of this that was added in 0.0.15a-05311904, the `copyOf` method is never called.
- Updated the contents of the `META-INF` folder.

# 0.0.17a-2014
## Additions
### Gameplay
**Controls**
- Holding down `TAB` while connected to a server displays a list of every online player.
  - The list is titled "Connected players:"
  - The box the list is displayed in is colored with a gradient. The top is `#000000` at 70% opacity and the bottom is `#131313` at 80% opacity.
  - Usernames are listed in rows of 2, if a player's username is over 120 pixels long it may overlap another player's username or the outside of the box.

**Username verification**
- Added the `mppass` applet parameter.
- When connecting to a server, the value of `mppass` is sent as the second string in the `00` packet.
  - If the `mppass` isn't set, but the `server`, `port`, `username`, and `sessionid` parameters are all set. The client will attempt to join the server, but will experience a NullPointerException when constructing the packet. Because the packet is constructed by a second thread, the packet will still be partially sent to the server.

## Changes
### Entities
**NetworkPlayer**
- Now uses a separate model instance than zombies. The model itself and the texture are unchanged.
  - The `model` field is no longer static.

**Particle**
- Changed its serialVersionUID.

### Gameplay
**Controls**
- Holding down `LSHIFT` or `RSHIFT` while pressing `F` now cycles through the different draw distances in reverse order.
- Pressing `T` no longer opens the chat when not connected to a server.
  - This prevents a NullPointerException from attempting to send a chat message when not connected to a server.

**Chat**
- The maximum length of a chat message was lowered to $`62 - username length`$. This is because longer chat messages would get cut off due to the string length limit of packets.
- Increased the number of chat messages that are visible at once to 10, or 20 when the chat is opened.
- Chat messages older than 10 seconds are now shown when the chat is opened.
- Chat messages now render 4 pixels lower, removing the gap between the messages and the textbox.

**Multiplayer**
- Changed the protocol version number to 4.
- The "Generate new level...", "Save level..", and "Load level.." buttons now appear grayed out when connected to a server. They can still be pressed.
- The xRot and yRot are no longer read read in the wrong order when receiving the initial `07` packet. The player's xRot can no longer be temporarily above 90 or below -90.
- The initial `07` packet received from the server now also sets the client's spawn instead of just teleporting the player to the server's spawn.
  - When setting the rotSpawn the yRot is converted incorrectly. It is multiplied by 320 instead of 360. The division by 256 is also done before casting to a float, meaning that the resulting rotSpawn is always a whole number.
- It is no longer possible to join a server as "guest" if no username is set.
  - Even if the `server` and `port` applet parameters are set, no attemp to join a server will be made unless the `username` and `sessionid` parameters are set as well.
- Connecting to a server is now done by a separate thread.
  - No `08` packets are sent by the main thread until the connection thread sends the `00` packet.
  - All packets received before the `00` packet is sent are ignored.
- Encountering an exception while writing or reading packets now prints the exception's stack trace and puts up an error screen titled "Disconnected!" and the exception, instead of just disconnecting the client.

### General
- Loading or generating a level now triggers the garbage collector.
- The font textures use a new `default.png` file. The old `default.gif` file is now unused.
  - The character `30` (`0`) now has a slash to differentiate it from the character `4F` (`O`).
- A stack trace is now printed to the log if an exception happens in the main loop.
- The level renderer now invokes `glGenLists(524288)` instead of every chunk invoking `glGenLists(2)`.
- The version number in the top left of the screen now reads "0.0.17a".
- Changed the game window title to "Minecraft 0.0.17a".
- Updated the contents of the `META-INF` folder.

# 0.0.18a_02
## Changes
### Entities
**NetworkPlayer**
- Added support for custom skins.
  - When another player joins a server, the client attempts to get the skin from `http://www.minecraft.net/skin/` + username + `.png`.
  - A 404 response prints "Failed to load texture for " + username to the log.
  - Succesfully loading a texture prints "Loading texture for " + username to the log.
- Changed how the body rotates in relation to the head.
  - Now slowly turns to match the head's yaw.
- Added `run` and `oRun` float fields.
  - `run` is multiplied by 0.9 every tick and incremented by 0.9 every tick the NetworkPlayer is moving.
  - `oRun` is equal to the value of `run` the previous tick.
- Added a non-transient `textures$7a7c7041` field which cannot be serialized.

### Gameplay
**Chat**
- It is now possible to type `24` (`$`), `40` (`@`), `5C` (`\`), and `7C` (`¦`) in the chat.

**Multiplayer**
- Receiving the `08` packet with a negative id now teleports the player instead of doing nothing.
  - This was added to support the `/teleport` command.

### General
- Changed the appearance of several characters.
  - The character `49` (`I`) now has serifs to differentiate it from character `6C` (`l`).
  - Moved the texture of the character `7B` (`{`) 1 pixel to the left to fix the issue with it having a width of 1.
  - Removed an extra pixel on the right side of the character `7D` (`}`).
- The version number in the top left of the screen now reads "0.0.18a_02".
- Changed the game window title to "Minecraft 0.0.18a_02".
- Updated the contents of the `META-INF` folder.

# 0.0.19a_04
## Additions
### Blocks
**stoneBrick**
- Can no longer be selected by pressing `3`. Discontinuing it without the use of header editing.☆⬟

**sand**
- Can no longer be selected by pressing `8`. Making several variations discontinued without the use of header editing.☆⬟

**sponge**
- Has an ID of `13`.
- Can be selected by pressing `3`.
- Placing down a sponge replaces every water and calmWater block in a 5x5x5 box with block ID `00`.
  - water or calmWater at the world edge between the ground and water levels gets replaced with water instead.
  - This does not cause block updates, allowing for sand or gravel above block ID `00`.
- Breaking a sponge causes block updates at every block in a 5x5x5 box.
- water cannot spread to within a 5x5x5 box around a sponge.
- Particles created by breaking a sponge have 0.9 times the gravity of typical particles.
- Can now be obtained without the use of header editing.⬠

**glass**
- Has an ID of `14`.
- Can be selected by pressing `8`.
- Behaves nearly identically to leaves.
  - The only difference being that 2 blocks of glass next to each other occlude each other's faces.
  - Particles created by breaking glass have the same gravity as most other blocks, instead of the decreased gravity of leaf particles.
- Can now be obtained without the use of header editing.⬠

### Gameplay
**networkMode**
- Added the "networkMode" field to the Level class.
- Only set to true when the client is connected to a server.
- When set to true certain block changes don't happen.
  - grass doesn't spread or decay.
  - bushes don't decay.
  - Liquids don't spread.
    - They can still switch between their flowing and calm blocks.
  - Liquids don't turn to rock when updated by the other liquid type.
  - sand and gravel don't fall.
  - Placing sponges doesn't remove nearby water and calmWater.

### General
**Hotbar**
- Added a hotbar to the bottom of the screen.
- Has 9 slots, 1 for each placeable block type.
- The currently selected block is highlighted.
- Replaces the block preview that used to be in the top right.
- Uses a newly added `gui.png` texture.

## Changes
### Blocks
**water, calmWater**
- Now have a procedurally generated dynamic texture.
- Increased the size of the visual model by 0.01 in all directions.
  - Adjacent water models overlapping, creating a visible grid inside bodies of water.

**lava, calmLava**
- Now have a procedurally generated dynamic texture.
- Increased the size of the visual model by 0.01 in all directions.
  - This causes z-fighting between adjacent blocks of lava.

### Entities
**NetworkPlayer**
- When stationary their arms are now at their side, swaying slowly.
- Turning is now interpolated correctly if they cross 360 degrees.
- Changed how the body rotates in relation to the head.

**Zombie**
- Now render incorrectly.
- Changed arm flailing slightly.

### World generation
- Terrain below the water level now has a higher height variance than before.
  - It now has 0.8 times the variance of terrain above the water level instead of 0.5 as it was previously.
  - The lowest Y level at which grass can generate is now Y 4 instead of Y 15, this potentially makes some block configurations possible without [header editing].⬠
- Made caves more random.
  - Every block along the length of a cave now has a 30% change of not carving any blocks.
  - The carving ellipsoid is now randomly shifted by up to 2 blocks in all cardinal directions.

### Gameplay
**Pause screen**
- Disabled buttons can no longer be pressed.
  - It is no longer possible to generate or load another worlds while being connected to a server.
  - It is no longer possible to save server worlds on a client. This discontinues sand or gravel above block ID `00` via server-client desync.☆
    - This also discontinues grass somewhere below floating sand or gravel or grass below Y 15 at least 3 blocks below a ring of goldOre, ironOre, coalOre, or floating sand or gravel.☆

**Timer**
- The in-game timer now uses LWJGL's `Sys.getTime()` instead of Java's `System.nanoTime()`.
- Added an adjustment term that speeds up the game if `System.currentTimeMillis()` and `Sys.getTime()` desync.
  - Every 1 second (as per `System.currentTimeMillis()`, an adjustment term gets set to the ratio of the number of milliseconds since the last check as measured by `System.currentTimeMillis()` and `Sys.getTime()`.
  - Passed time is multiplied by this adjustment term.
    - Even with this adjustment only up to 1 second worth of ticks (20 ticks) can be executed in a frame, any extra ticks do *not* carry over to the next frame.
- Changing the system clock can now speed up the game temporarily.
  - Because of the adjustment the speed up lasts 1 second instead of only 1 frame.

**Multiplayer**
- Changed the protocol version number to 5.
- It is now possible to type the character `3B` (`;`) in the chat.
- The client no longer sends position packets until it finishes loading the server world (receives the `04` packet).
- The length of strings is now properly included in the length of a packet, preventing a BufferUnderflowException in certain scenarios.

**Miscellaneous**
- The near and far clipping planes of the frustum used when picking blocks are now 0.2 and 10 blocks from the player instead of 0.05 and 1024 blocks.
- Negative block IDs now only crash in the same circumstances as other invalid IDs instead of also crashing due to an ArrayIndexOutOfBoundsException in many cases.
  - Blocks can now be placed inside negative block IDs without crashing.
  - Being within block picking range of, or attempting to move inside a negative block ID no longer crashes.
  - Updating the light depth no longer crashes if a negative block ID is above any valid ID.
  - Negative block IDs no longer crash when adjacent to a valid block face that they could occlude.

### General
- The game is now synced to 100 frames per second.
- Strings ending with `26` (`&`) no longer crash the game on rendering.
- The version number now reads "0.0.19a_04".
- The game window is now titled "Minecraft 0.0.19a_04".
- Updated the contents of the `META-INF` folder.
- Added new block textures to and slightly changed one of the placeholder textures in the `terrain.png`.

# 0.0.19a_06-0137
## Changes
### Gameplay
**Timer**
- The in-game timer now once again Java's `System.nanoTime()` instead of LWJGL's `Sys.getTime()`.
- Changed how time adjustment works.
  - Once per second (as per `currentTimeMillis`), the ratio between the number of milliseconds since the last check as measured by `currentTimeMillis` and `nanoTime` is calculated.
  - The time adjustment is set to 0.8 times the previous time adjustment plus 0.2 times the ratio.
    - Previously the time adjustment was equal to the raio.
    - As a consequence the speed up can now last longer than 1 second.

### General
- The game is no longer synced to 100 frames per second, instead the main thread sleeps for 3 milliseconds every frame.
- The version number now reads "0.0.19a_06".
- The game window is now titled "Minecraft 0.0.19a_06".
- Updated the contents of the `META-INF` folder.

# 0.0.20a_01
## Additions
### Blocks
**cloth**
- Comes in 16 colors. They have IDs of `15` to `24`.
- The 16 colors are often unofficially called red, orange, yellow, chartreuse, green, spring green, cyan, capri, ultramarine, purple, violet, magenta, rose, dark grey, light grey and white.
- Can now be obtained without the use of header editing.⬠

**flower, rose, mushroom1, mushroom2**
- Have IDs of `25`, `26`, `27` and `28`.
- Behave identically to bushes.
- mushroom1 is based on the penny bun.
- mushroom2 is based on the fly amanita.
- Can now be obtained without the use of header editing.⬠

**goldBlock**
- Has an ID of `29`.
- Can now be obtained without the use of header editing.⬠

### Gameplay
**Block Selection screen**
- Says "Select block".
- Can be opened by pressing `B`.
- Displays the 32 available blocks in 4 rows.
  - The following blocks can be selected: rock, stoneBrick, dirt, wood, treeTrunk, leaves, bush, flower, rose, mushroom1, mushroom2, sand gravel, glass, sponge, goldBlock and the 16 cloth colors.
    - This recontinues stoneBrick and sand in unnatural positions.⬠⬟
  - The only blocks that can't be selected are grass, unbreakable, water, calmWater, lava, calmLava, goldOre, ironOre and coalOre.
- Hovering over a block makes it larger.
- Clicking a block adds it to the hotbar.
  - It replaces the block in the currently selected slot.
  - If the block was already elsewhere in the hotbar it swaps places with the block in the currently selected slot.

## Changes
### Blocks
**unbreakable**
- Can no longer be broken unless the player's userType is at least 100.

### Entities
**Player**
- Added the inventory and userType fields.
  - userType defaults to 0.
- Changed its serialVersionUID.

**Zombie**
- Now renders correctly again.

### Gameplay
**Hotbar**
- Reversed scrolling direction, scrolling up now cycles through hotbar slots to the left.
- Changed the default contents of the hotbar.
  - It's now rock, stoneBrick, dirt, wood, treeTrunk, leaves, bush, flower and rose instead of rock, dirt, sponge, wood, bush, treeTrunk, leaves, glass and gravel.

**Multiplayer**
- Changed the protocol version number to 6.
- Added a byte containing a player's userType to the `00` packet.
  - The client sets the player's userType based on the contents of the clientbound packet, if it's at least 100 the player will be able to break unbreakable.

### General
- The version number now reads "0.0.20a_01".
- The game window is now titled "Minecraft 0.0.20a_01".
- Changed the lighting used when rendering entities.
  - The lighting change also affects NetworkPlayer's usernames, which can make them difficult to read in certain situations.
- Removed the 3 millisecond sleep that ran every frame.
- Clicking off of the game no longer reopens the pause menu if it was already open.
- Updated the `terrain.png` to include textures for the new blocks.
  - The flower texture replaced an unused water texture.
  - Fixed one of the placeholder textures that was slightly different from the rest.
  - Slighlty modified of the placeholder textures.
- Added an unused `char2.png` texture, which is a whited out version of `char.png`.
- Updated the contents of the `META-INF` folder.

# 0.0.20a_02
## Changes
### Blocks
**water, calmWater, lava, calmLava**
- Instead of having a 1.02x0.92x1.02 block model, now have a 1x0.9x1 block model shifted by 0.01 blocks in the positive X, Y and Z directions.
  - This is to fix opaque blue lines that were visible in bodies of water due to models overlapping.

### Entities
**NetworkPlayer**
- The entity lighting change from the previous version no longer affects NetworkPlayer's usernames.

### General
- The version number now reads "0.0.20a_02".
- The game window is now titled "Minecraft 0.0.20a_02".
- Updated the contents of the `META-INF` folder.

# 0.0.21a-2008
## Changes
### Gameplay
**Select Block screen**
- The area where a block has to be clicked to be selected has been shifted by 3 pixels to the left and down.
- Opening the select block screen no longer tints the whole screen gray, instead only a 240x150 rectangle is tinted a more opaque gray.
- Hovering over a block now draws a white square around it instead of only making the block bigger.
- It is now move, scroll throught the hotbar, change the selected hotbar slot by pressing number keys, invert the mouse axis and change the fog distance while the select block screen is opened.

**Block picking**
- Changed how blocks are picked.
- The game no longer renders faces near the player to determine which should be picked.
- A ray is now cast from the player in the direction of the camera and the first non-liquid block within a distance of 5 blocks is picked.
  - Pointing the camera exactly at a block edge that is in a strictly negative direction from the player causes the game to freeze due to an infinite loop.
  - Due to $`999.0`$ being used as a sentinel value, block picking across an X, Y or Z coordinate of $`999`$ can result in the block being picked not being the closest one to the player.
  - If the player's position and the position 5 blocks in front of them either have the same coordinate or are on either side of the coordinate $`999`$ block picking breaks down further and can result in the block being picked being hundreds of blocks from the player.

### General
- The version number now reads "0.0.21a".
- The game window is now titled "Minecraft 0.0.21a".
- The game no longer attempts to open the pause menu every frame that the window is inactive.
  - Since 0.0.20a_01 the pause menu would not actually reopen every frame, however the check for whether the pause menu is already opened was still performed.
- Updated the contents of the `META-INF` folder.

# 0.0.21a_01
## Changes
### Gameplay
**Block picking**
- Block picking now only checks a maximum of 20 blocks to prevent the game freezing from an infinite loop.

### General
- The version number now reads "0.0.21a_01".
- The game window is now titled "Minecraft 0.0.21a_01".
- Updated the contents of the `META-INF` folder.

# 0.0.22a_05
## Additions
### Entities
- Added the walkDist and makeStepSounds fields.
  - Whenever an entity moves, walkDist is incremented by 0.6 times the horizontal distance travelled.
  - If makeStepSounds is true, whenever walkDist increases above 1.0 the block that is 0.2 blocks below the entity's feet is checked. If the block has a positive ID a corresponding step sound is played and walkDist is reduced to its fractional part.
    - An entity walking atop a positive invalid block ID causes a NullPointerException.
- All entities spawn with makeStepSounds set to true except for Particles.
  - Zombies updated from older versions have makeStepSounds set to false.☆

### General
**Sound**
- Added sound support.
  - Uses the J-Ogg library by Tor-Einar Jarnbjo for decoding Ogg containers with Vorbis encoded audio.
  - Supports directional audio with 2 audio channels at a 44.1 kHz sampling rate.
- When the game is launched it reads from `http://www.minecraft.net/resources/` to get a list of assets to download along with their respective sizes.
  - The assets are downloaded into a `.minecraft/` directory whose location depends on the operating system.
    - On linux and solaris it's located in the user's home directory.
    - On windows it's located in the appdata directory if it exists, or the user's home directory otherwise.
    - On macos it's located inside the `Library/Application Support/` directory inside the user's home directory.
    - On unknown operating systems it's located in the user's home directory, but it's named `minecraft/` instead.
  - Assets aren't downloaded if a file with the same name and size already exists.
  - Individual assets are downloaded from `http://www.minecraft.net/resources/` + the asset's name with all spaces replaced with `%20`.
  - Only assets that end up in either the `sound/` or `music/` subdirectories are used.
    - All children of the `sound/` directory are added to lists inside a hashmap with the list's key being the child's name with all `/` replaced with `.` and all trailing digits removed.
    - The same is done for the children of the `music/` directory.
    - When a sound is to be played a sound file from inside the corresponding list is chosen and played.
- Pressing `M` toggles between muting and unmuting all sound.
- Added music, it first starts playing after 60 seconds, and subsequently randomly between 300 and 1199.999 seconds.
  - The music track that is played is randomly chosed among those whose name `calm` optionally followed by any number of digits.
- Breaking or walking on top of blocks now produces sound. The sound they make depends on the type of block.
- There are 7 types of sounds, though some are the same sound played at a different pitch or volume:

| name | sound file name | volume | pitch | blocks |
| --- | --- | :---: | :---: | --- |
| none | - | 0.0 | 0.0 | bush, water, calmWater, lava, calmLava, flower, rose, mushroom1, mushroom2 |
| grass | `step.grass` | 0.6 | 1.0 | grass, dirt, leaves |
| cloth | `step.grass` | 0.7 | 1.2 | sponge, cloth |
| gravel | `step.gravel` | 1.0 | 1.0 | sand, gravel |
| stone | `step.stone` | 1.0 | 1.0 | stone, stoneBrick, unbreakable, goldOre, ironOre, coalOre |
| metal | `step.stone` | 1.0 | 2.0 | glass, goldBlock |
| wood | `step.wood` | 1.0 | 1.0 | wood, treeTrunk |

- Sounds have some random variation.
  - The volume is divided by a random number between 0.5 and 0.7.
  - The pitch is divided by a random number between 0.9 and 1.1.
- Step sounds are played with their volume multiplied by 0.75.
- Block breaking sound are played with their volume averaged with 1.0 and their pitch multiplied by 0.8.
- The value referred to as "pitch" actually just changes the speed at which the sound is played.
- Block breaking sounds are stationary, while step sounds follow the entity that caused them.

## Changes
### Blocks
**lava, calmLava**
- Changed the animated texture to be brighter.
- The texture is now more red on average.

### Entities
**Particle**
- Blocks now only produce particles if they make sound. As such bush, flower, rose, mushroom1 and mushroom2 no longer produce particles when broken.
  - This change also affects water, calmWater, lava and calmLava, but they couldn't produce particles even before this change on account of them not being able to be selected to be broken.
- Changed its serialVersionUID.

### Gameplay
**Multiplayer**
- Receiving the kick packet (`0E`) now actually disconnects the client instead of the connection only being terminated by the server.
- Packets from a server are no longer read when the client is being shown an error screen.

### General
**Chat**
- Chat messages are now separated by offset by 9 pixels from each other instead of 8.
- Moved the chat up by 4 pixels.

**Miscellaneous**
- The main thread now sleeps for 5 milliseconds every frame, which limits the fps to 200.
- The version number now reads "0.0.22a_05".
- The game window is now titled "Minecraft 0.0.22a_05".
- Updated the contents of hte `META-INF` folder.

[Header editing]: ../complex-methods/header-editing.md