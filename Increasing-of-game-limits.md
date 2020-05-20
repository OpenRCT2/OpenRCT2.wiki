# Can OpenRCT2 increase the number of ...
Not yet. OpenRCT2 currently still uses the SV6 format that RCT2 used, which is quite a rigid format. While it has the advantage of being able to export games to vanilla RCT2, it also comes with technical restrictions:
* Some of the game structures only allow usually one or two bytes for indexing.
* The space allocated for these structures is fixed in the original game memory, so we can't just raise it.
* Changing structures would lead to saved games and scenarios would no longer be compatible with RCT2.

As such, we need a wholly new save format. As part of that, we plan to massively increase limits and also allow for a more flexible format in general.

# Limits
* 128 ride types
* 252 small scenery types
* 128 large scenery types
* 128 wall types
* 32 banner types
* 16 path types
* 15 path accessory types
* 19 scenery groups
* 1 park entrance type
* 255 rides
* 200 staff members
* 10000 sprites
* 196096 map elements
* 1024 user strings
* 250 banners
* 256x256 map size
* 4 stations per ride
* 31 cars / trains per ride
* 2 peep spawns
* 4 park entrances
* and more...