# Commands

## Selection Commands

### Position selection commands
| Usage              | Description                                             | Aliases      |
|--------------------|---------------------------------------------------------|--------------|
| `//pos1`, `//pos2` | Set player location as either first or second position. | `//1`, `//2` |

### Wand command
| Usage    | Description                         | Aliases |
|----------|-------------------------------------|---------|
| `//wand` | Add wand axe to player's inventory. | None    |

### Fill command
| Usage              | Description                                        | Aliases |
|--------------------|----------------------------------------------------|---------|
| `//fill <pattern>` | Set all the block from the selection to a pattern. | `//set` |

### Outline command
| Usage                 | Description                                      | Aliases  |
|-----------------------|--------------------------------------------------|----------|
| `//outline <pattern>` | Cover every outer part of region with a pattern. | `//hset` |

* Pattern format is exactly same as in [Fill command](#parttern-format)

### Walls command
| Usage               | Description                                                                                                                  | Aliases |
|---------------------|------------------------------------------------------------------------------------------------------------------------------|---------|
| `//walls <pattern>` | Build the walls around the outer edges of region. The walls' height are equal to the maximum height of the region selection. | None    |

* Pattern format is exactly same as in [Fill command](#parttern-format)

### Center command
| Usage      | Description                                                                                  | Aliases |
|------------|----------------------------------------------------------------------------------------------|---------|
| `//center` | Create a pattern block(s) at the exact center of the region. Varying from 1x1 to 2x1 to 2x2. | None    |

### Move command
| Usage                | Description                                            | Aliases |
|----------------------|--------------------------------------------------------|---------|
| `//move <x> <y> <z>` | Move every block in the selection by specified vector. | None    |

- X, Y, Z coordinates are not coordinates of final position.
    - For example, vector with coordinates `1, 2, -1` with vector `1, 0, 1` would move to `2, 2, 0`.

# Specifying blocks (Block pattern format)
- To specify block, find its identifier (which is mostly same as the block name) eg. `cobblestone`, `diamond_block, red_stained_glass`
  - Finally, with some command the pattern could look this way: `//set cobblestone`
  - Those identifiers could be found on [Minecraft wiki](https://minecraft.fandom.com/wiki/Wool#ID), but as a Minecraft: Java edition id, or in [PocketMine source code](https://github.com/pmmp/PocketMine-MP/blob/stable/src/item/StringToItemParser.php).
  - **Legacy Block Ids (e.g. `1:5` for andesite) are deprecated, and may not work. You should use block identifiers as mentioned above.**
- It is possible to specify more blocks with `//set cobblestone,diamond_block`
  - There must **NOT** be a space before or after comma 
  - When using this pattern, random blocks will be chosen for the action
  - It's also possible to change ratio of blocks with percentage `//set 90%grass,10%grass_path`.
- To clear area, use `air`, as a block identifier since air is regular block.