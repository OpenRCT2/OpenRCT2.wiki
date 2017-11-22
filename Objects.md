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