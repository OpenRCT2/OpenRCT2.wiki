The following is a list of fields and addresses whose meaning has been identified but are not yet named in the code base. These values are collected here to be committed in regular batches. 

***
## New things
* ride.var_001 identifies the rollercoaster type
* ride.var_140 is the ride intensity level in hundreds (e.g. Intensity of 6.50 is 650)

* peep.7C[32] 256 bit array for rides been on.
* peep.A0 32 bit integer, cash in pocket
* peep.A4 32 bit integer, cash spent
* peep.F9 favourite ride
* peep.1D (peep>pad_14[0x0A]) 8bit integer, states the direction the peep is facing (0x00 South, 0x08 West, 0x10 North, 0x18 East, [ref](http://koala.corsix.org/TH/directions.gif))