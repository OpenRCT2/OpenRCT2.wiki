# Can OpenRCT2 increase the number of ...

**As of November 2021, we have now merged the new save format into develop and the limits have been increased. This page might be reworked into generic documentation about the SV6 format.**

Not yet. OpenRCT2 currently still uses the SV6 format that RCT2 used, which is quite a rigid format. While it has the advantage of being able to export games to vanilla RCT2, it also comes with technical restrictions:
  * Some of the game structures only allow usually one or two bytes for indexing.
  * The space allocated for these structures is fixed in the original game memory, so we can't just raise it.
  * Changing structures would lead to saved games and scenarios would no longer be compatible with RCT2.

As such, we need a wholly new save format. As part of that, we plan to massively increase limits and also allow for a more flexible format in general. See the status for that on [[New save format status]].

# Limits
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
256x256 | Map size
4       | Stations per ride
31      | Cars / trains per ride
2       | Peep spawns
4       | Park entrances
and more...
