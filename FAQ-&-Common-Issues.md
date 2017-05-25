The following is a process of how to solve common problems with the game, providing that they have a solution.

### Can OpenRCT2 increase the number of ...?
Not yet. See [here](https://github.com/OpenRCT2/OpenRCT2/wiki/Increasing-of-game-limits) why.

### When using multiplayer, I get frequent desyncs.
This is because the original RCT2 had no multiplayer, and was thus not set up to accomodate it. This doesn't mean we won't fix it, however. Most desync issues are already reported, but if it isn't, please report it.

### Why was the tutorial removed?
The tutorials in RCT2 used a simple system that consisted of recorded keystrokes, mouse movements and mouse clicks. This required a fixed placement of interface buttons and also needed to be recorded separately for every resolution. Since OpenRCT2 has many interface additions, more flexible button placement and supports and infinite amount of resolutions, this system was not suitable.

This does not mean OpenRCT2 won't have a tutorial, though. It does need a whole new implementation to work and it has lower priority than implementing the game itself, but we will want one in the end.

### How can I close the console?
To close the console, one may do any of the following:
* type _hide_, _quit_ or _exit_
* press the key between the _tab_ and _escape_ keys<sup>1</sup>

<sup>1</sup>_(On US keyboards, this key is labelled with the ` (grave) and ~ (tilde) symbols. Other layouts will most likely have different symbols printed on them, or might require pressing twice or together with the Alt Gr function key.)_

### Why does OpenRCT2 use TCP instead of UDP for multiplayer?
With UDP, packets can easily arrive in the wrong order or not at all. The advantage is lower overhead. TCP solves the mentioned problems at protocol level. Because OpenRCT2 does not send a large amount of updates (it doesn't send peep positions for example, those are calculated by the clients) the higher overhead of TCP is not a problem, while the extra accuracy helps to prevent desyncs.

### I've set my RCT1 path and disabled scenario unlocking, but where's Mega Park?
Mega Park is usually unlocked and shown upon successful completion of all RCT1 (not CF/AA & LL) scenarios, but can be unlocked by setting `scenario_hide_mega_park` in the config file to `false` and reloading OpenRCT2.