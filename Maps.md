Every tile on the current map is made up of rct_map_elements. There can be multiple rct_map_elements at each tile coordinate. The elements at each tile are in height order. The last element at a coordinate has the last_tile flag set.

# rct_map_element Structure
Each rct_map_element is made up of 8 bytes. There are 8 different types of map element and they all have the same structure for the first 4 bytes:

| Byte | Offset Name | Notes
|-----|-------------|------
| 0 | Type | 0bXXYY_YYZZ where Y is the type (see table below), X is specific to type see below, Z is the rotation
| 1 | Flags | See table below
| 2 | Base Height | The lowest point of the tile. Multiply by 8 to get real units.
| 3 | Clearance Height | The highest point of the tile. Multiply by 8 to get real units.

### Type Table

Index | Type 
------|-----
0 | Surface
1 | Path
2 | Track
3 | Scenery Small (Single Tile)
4 | Entrance
5 | Fence
6 | Scenery Large (Multiple Tile)
7 | Banner
8-15 | Not Used. Can cause odd issues if used

### Flags Table

Index | Description
------|---------
0 | 
1 |
2 |
3 |
4 | Ghost (Tile drawn white to indicate where construction will go)
5 | Broken (Used to indicate benches, bins, etc. are broken)
6 |
7 | Last Tile at coordinate

## Surface Elements

| Byte | Offset Name | Notes
|-----|-------------|------
| 0 | Type | 0bE?YY_YY?T where E is vertical edge style (extra bit), T is terrain style (extra bit)
| 4 | Slope | 0bEEES_SSSS where E is the vertical edge style, S is slope
| 5 | Terrain | 0bTTTW_WWWW where T is terrain style, W is water height.
| 6 | Grass Length | 0 to 6 (0 = Mowed, 1 = Clear, 4 = Clumps)
| 7 | Ownership | 0bOOOO_FFFF where O is ownership flags and F are park fence direction flags.

## Path Elements

## Track Elements

## Scenery Small (Single Tile) Elements

## Entrance Elements

## Fence Elements

## Scenery Large (Multiple Tile) Elements

## Banner Elements