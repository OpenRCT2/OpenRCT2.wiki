The new save format work can be divided into two kinds:
  * Refactoring the code so that it can take raised limits.
  * Loading/saving to a new format.

The current approach is to first work on the former, so that changes can be tested and reviewed individually.

# Status of limits
*Refactor work done* means that all the necessary preparation has been done and the old limit is only enforced by SV6 saving compatibility.

What              | Current value | Planned value | Status
----              | ------------- | ------------- | ------
Rides in park     | 255           | 1000          | Most uint8_t have been replaced by uin16_t, `null` value still has to be changed to `0xFFFF`
Trains per ride   | 31            | 255           | Refactor work done
Stations per ride | 4             | 255           | Refactor work done
Object limits     |               |               |
Rides             | 128           | 1000          | Refactor work done
Small scenery     | 252           | 1000          | Refactor work done
Large scenery     | 252           | 1000          | Refactor work done
Walls             | 128           | 1000          | Refactor work done
Banners           | 32            | 100           | Refactor work done
Path additions    | 15            | 100           | Refactor work done
Scenery groups    | 19            | 100           | Needs rework of the Scenery window
Surface types     | 15            | 100           | Refactor work done
Edge types        | 16            | 100           | Refactor work done
