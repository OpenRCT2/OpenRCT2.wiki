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
* [ ] Name
* [ ] Images
* [ ] Price
* [ ] Removal price
* [ ] Scenery tab
* [ ] Tool icon
* [ ] Height
* [ ] Animation delay
* [ ] Animation mask
* [ ] Animation frame count
* [ ] Animation frame offsets[]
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
* [ ] Name
* [ ] Images
* [ ] Price
* [ ] Removal price
* [ ] Scenery tab
* [ ] Tool icon
* [ ] Scroll type (used as is banner flag)
* [ ] 3D font
  * [ ] offset[2]
  * [ ] Max width
  * [ ] var_d
  * [ ] Flags
    * [ ] Is vertical
    * [ ] Is two lines
  * [ ] Glyphs[]
    * { image, width, height, var_3 }
* [ ] Tiles[]
  * { x, y, z, z-clearance, flags }
* [ ] Flags
  * [ ] Has primary colour
  * [ ] Has secondary colour
  * [ ] Is 3D banner
  * [ ] Is animated
  * [ ] Is photogenic

## Wall
* [ ] Name
* [ ] Images
* [ ] Price
* [ ] Scenery tab
* [ ] Tool icon
* [ ] Scroll type (only applicable if "Is banner")
* [ ] Flags
  * [ ] Has primary colour
  * [ ] Has glass
  * [ ] Don't allow on slope
  * [ ] Is banner
  * [ ] Is door
  * [ ] Is long door animation
  * [ ] Has secondary colour
  * [ ] Has ternary colour
* [ ] Flags 2
  * [ ] Disable primary colour
  * [ ] Door sound (mask = 0x06)
  * [ ] Is opaque
  * [ ] Is animated

## Banner
* [ ] Name
* [ ] Images
* [ ] Price
* [ ] Scenery tab
* [ ] Scroll type
* [ ] Flags
  * [ ] Has primary colour

## Footpath
* [ ] Name
* [ ] Images (ground)
* [ ] Images (bridge)
* [ ] Queue banner scroll type
* [ ] Support type
 * Pole | Box
* [ ] Flags
  * [ ] HAS_SUPPORT_BASE_SPRITE
  * [ ] HAS_PATH_BASE_SPRITE
  * [ ] Editor only

## Footpath Item
* [ ] Name
* [ ] Images
* [ ] Price
* [ ] Scenery tab
* [ ] Tool icon
* [ ] Draw type
  * Lights | Bins | Benches | Jumping Fountains
* [ ] Flags
  * [ ] Is bin
  * [ ] Is bench
  * [ ] Is breakable
  * [ ] Is lamp
  * [ ] Is jumping fountain (water)
  * [ ] Is jumping fountain (snow)
  * [ ] Don't allow in queue
  * [ ] Don't allow on slope
  * [ ] Is queue screen

## Scenery Group
* [ ] Name
* [ ] Tab image
* [ ] Tab priority (tabs are sorted by this number)
* [ ] Entertainer costumes
* [ ] Scenery items[]

## Park Entrance
* [ ] Name
* [ ] Images
* [ ] Scroll type
* [ ] Scroll height

## Water
* [ ] Name
* [ ] Palette
* [ ] Flags
  * [ ] Allow ducks