### Stage (add images)

A stage is the made up of 12 tiles during a battle. This is what the players stand on. The only thing that can be changed is the texture of each stage (via the `Tile` objects). Players can only move once per turn.

`Stage(name, pull, range, base_texture="clearing_base_texture", active_texture="clearing_active_texture", project_texture="clearing_project_texture", trap_texture="clearing_trap_texture")`

param             | description
----------------- |--------------
name              | Name of the stage
pull              | This is how much CP the player will lose every turn
range             | Random offset to `pull`
base_texture      | Texture of the tile when not moving
active_texture    | Texture of the tile when players are standing on them
project_texture   | Texture of potential tiles when moving
trap_texture      | Texture of tile when trap is active

Note: texture are defined by default

Example:

`$ clearing = Stage(name='Clearing', pull=1, range=1)

Usage (methods)

- `remove_chakra()` returns the chakra that will drained every turn from player and enemy

When the `Stage` object is initialised inside the `__init__` method it creates 12 `Tile` objects with the relevant textures.

Code:

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/stage.rpy#L14

### Tiles

In the below pic the tiles are numbered by position.

![tiles](https://github.com/paktek123/raiser_rpg_framework/blob/master/screenshots/screenshot1.png)

`Tile(position, pos, idle, hover, trap, project_tex, stage)`

param             | description
----------------- |--------------
position          | Integer, 1 - 12 (1 is left, 12 is right) 
pos               | `Position` object for tile
idle              | idle texture
hover             | hover texture
trap              | trap texture
project_tex       | project texture
stage             | `Stage` object

Usage (methods)

This is mainly for internal use, please refer to the code if interested.

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/tile.rpy#L92

### Tile Helpers

https://github.com/paktek123/raiser_rpg_framework/blob/master/core/tile.rpy#L135

