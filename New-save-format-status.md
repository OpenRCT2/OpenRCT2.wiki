The new save format work can be divided into two kinds: refactoring the code so that it can take raised limits, and loading/saving to a new format. The current approach is to first work on the former, so that changes can be tested and reviewed individually.

Status of limits
================

|What|Current value|Planned value|Status|
|----|-------------|-------------|------|
|Rides in park|255|500|Most uint8_t have been replaced by uin16_t, "null" value still has to be changed to 0xFFFF|
|Object limits||||
|Rides|128|500|Refactor work done
|Small scenery|252|1000|Needs refactor work in TopToolbar.cpp, otherwise done
|Large scenery|252|1000|Needs refactor work in TopToolbar.cpp, otherwise done
|Walls|128|1000|Needs refactor work in TopToolbar.cpp, otherwise done
|Banners|32|100|Needs refactor work in TopToolbar.cpp, otherwise done
|Path additions|15|100|Needs refactor work in TopToolbar.cpp, otherwise done
|Scenery groups|19|30|Needs rework of the Scenery window
|Surface types|"15"|100|Refactor work done
|Edge types|"16"|100|Refactor work done
