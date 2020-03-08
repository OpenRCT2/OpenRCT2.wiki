# Can OpenRCT2 increase the number of ...
Not yet... OpenRCT2 is committed to maintaining compatibility with vanilla game at least until all of existing features get implemented.

The technical restrictions exist because:
* Some of the game structures only allow usually one or two bytes for indexing.
* The space allocated for these structures is fixed in the original game memory.
* Saved games and scenarios would no longer be compatible with rct2.

When all of the features we can implement without breaking compatibility with vanilla game and we move on to our own format, these limits will be raised.

# Limits
* 128 ride types
* 252 small scenery types
* 128 large scenery types
* 128 wall types
* 32 banner types
* 16 path types
* 15 path accessory types
* 19 scenery sets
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