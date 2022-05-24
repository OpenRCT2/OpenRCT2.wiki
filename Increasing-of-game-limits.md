In November 2021, OpenRCT2 introduces the new save format (NSF) to the develop version, after working on it (on and off) for several years. With version v0.4.0, it also found its way to a release.

This new save format was needed to solve several limitations of the old SV6 format, which was inherited from vanilla RCT2 and used to save parks until that point. (It is still possible to _import_ SV6 parks, and that will never change. The same applies to SV4 saves.)

Some of the technical restrictions of the SV6 format were:
  * Some of the game structures only allow usually one or two bytes for indexing.
  * The space allocated for these structures is fixed in the original game memory, so we can't just raise it.
  * Changing structures would lead to saved games and scenarios would no longer be compatible with RCT2.

As such, we needed a wholly new save format.

# SV6 limits
Amount  | What
------  | ----
128     | Ride types
252     | Small scenery types
128     | Large scenery types
128     | Wall types
32      | Banner types
16      | Path types
15      | Path accessory types
19      | Scenery groups
1       | Park entrance type
255     | Rides
200     | Staff members
10000   | Sprites
196096  | Map elements
1024    | User strings
250     | Banners
254×254 | Map size (not counting the invisible ring of tiles around it)
4       | Stations per ride
31      | Cars / trains per ride
2       | Peep spawns
4       | Park entrances

