There are 11 different types of object:

| Index | Object Type |
|-------|-------------|
| 0 | Ride |
| 1 | Small Scenery |
| 2 | Large Scenery (Multi-tile) |
| 3 | Wall (Fence) |
| 4 | Banner |
| 5 | Path |
| 6 | Path Bits |
| 7 | Scenery Sets |
| 8 | Park Entrances |
| 9 | Water |
| 10 | Scenario Text |

# objexport checklist

## Ride
* [ ] Name
* [ ] Description
* [ ] Capacity
* [ ] Vehicle name (new)
* [ ] Images
* [ ] Excitement multiplier
* [ ] Intensity multiplier
* [ ] Nausea multiplier
* [ ] Max height
* [ ] Enabled track pieces
* [ ] Ride types[] (e.g. maze, slide, food shop)
* [ ] Ride categories[] (e.g. transport, thrill, water)
* [ ] Shop items[]
* [ ] Min cars in train
* [ ] Max cars in train
* [ ] Cars per flat ride
* [ ] Number of non-passenger cars
* [ ] Tab vehicle index
* [ ] Default vehicle index
* [ ] Front vehicle index
* [ ] Second vehicle index
* [ ] Third vehicle index
* [ ] Back vehicle index
* [ ] Vehicle colour presets[]
  *  { Main, Additional 1, Additional 2 }
* [ ] Vehicles[]
  * [ ] Rotation frame mask
  * ...
* [ ] Flags
  * [ ] Has track colour (main)
  * [ ] Has track colour (additional)
  * [ ] Has track colour (supports)
  * ...

## Small Scenery
* [x] Name
* [x] Images
* [x] Price
* [x] Removal price
* [ ] Scenery tab
* [x] Tool icon
* [x] Height
* [ ] Animation delay
* [ ] Animation mask
* [ ] Animation frame count
* [x] Animation frame offsets[]
* [ ] Flags
    * [ ] Is full tile
    * [ ] SMALL_SCENERY_FLAG_VOFFSET_CENTRE
    * [ ] Requires flat surface
    * [ ] Rotatable
    * [ ] Animated
    * [ ] Can wither
    * [ ] Can be watered
    * [ ] Has overlay image (UI only)
    * [ ] SMALL_SCENERY_FLAG_DIAGONAL
    * [ ] Has glass
    * [ ] Has primary colour
    * [ ] SMALL_SCENERY_FLAG_FOUNTAIN_SPRAY_1
    * [ ] SMALL_SCENERY_FLAG_FOUNTAIN_SPRAY_4
    * [ ] Is clock (peep checks time and frames are for each hour:minute of day)
    * [ ] SMALL_SCENERY_FLAG_SWAMP_GOO
    * [ ] Has animation frame offsets (can be derived)
    * [ ] SMALL_SCENERY_FLAG17
    * [ ] Must be on surface
    * [ ] Prohibit walls
    * [ ] Has secondary colour
    * [ ] No supports
    * [ ] SMALL_SCENERY_FLAG_VISIBLE_WHEN_ZOOMED 
    * [ ] SMALL_SCENERY_FLAG_COG
    * [ ] Allow supports above
    * [ ] SMALL_SCENERY_FLAG_HALF_SPACE
    * [ ] SMALL_SCENERY_FLAG_THREE_QUARTERS
    * [ ] Supports have primary colour
    * [ ] SMALL_SCENERY_FLAG27

## Large Scenery
* [x] Name
* [x] Images
* [x] Price
* [x] Removal price
* [x] Scenery tab
* [x] Tool icon
* [x] Scroll type (used as is banner flag)
* [x] 3D font
  * [x] offset[2]
  * [x] Max width
  * [x] Number of Images
  * [x] Flags
    * [x] Is vertical
    * [x] Is two lines
  * [x] Glyphs[]
    * { image, width, height }
* [x] Tiles[]
  * { x, y, z, z-clearance, flags }
* [x] Flags
  * [x] Has primary colour
  * [x] Has secondary colour
  * [x] Is 3D banner
  * [x] Is animated
  * [x] Is photogenic

## Wall
* [x] Name
* [x] Images
* [x] Price
* [x] Height
* [x] Scenery tab
* [x] Tool icon
* [x] Scroll type (only applicable if "Is banner")
* [x] Flags
  * [x] Has primary colour
  * [x] Has glass
  * [x] Don't allow on slope
  * [x] Is banner
  * [x] Is door
  * [x] Is long door animation
  * [x] Has secondary colour
  * [x] Has ternary colour
* [x] Flags 2
  * [x] Disable primary colour
  * [x] Door sound (mask = 0x06)
  * [x] Is opaque
  * [x] Is animated

## Banner
* [x] Name
* [x] Images
* [x] Price
* [x] Scenery tab
* [x] Scroll type
* [x] Flags
  * [x] Has primary colour

## Footpath
* [x] Name
* [x] Images (ground) (currently listed, but not separate)
* [x] Images (bridge) (game always assumes +109 from ground)
* [x] Queue banner scroll type (always set to '0', not to be confused with 255)
* [x] Support type
 * Pole | Box
* [x] Flags
  * [x] HAS_SUPPORT_BASE_SPRITE
  * [x] HAS_PATH_BASE_SPRITE
  * [x] Editor only

## Footpath Item
* [x] Name
* [x] Images
* [x] Price
* [x] Scenery tab
* [x] Tool icon
* [x] Draw type
  * Lights | Bins | Benches | Jumping Fountains
* [x] Flags
  * [x] Is bin
  * [x] Is bench
  * [x] Is breakable
  * [x] Is lamp
  * [x] Is jumping fountain (water)
  * [x] Is jumping fountain (snow)
  * [x] Don't allow in queue
  * [x] Don't allow on slope
  * [x] Is queue screen

## Scenery Group
* [x] Name
* [x] Tab image ((MS: only images in general, does this count?))
* [x] Tab priority (tabs are sorted by this number)
* [x] Entertainer costumes
* [x] Scenery items[]

## Park Entrance
* [x] Name
* [x] Images
* [x] Scroll type
* [x] Scroll height

## Water
* [x] Name
* [x] Palette ((MS: If "images" are palette, then yes))
* [x] Flags
  * [x] Allow ducks