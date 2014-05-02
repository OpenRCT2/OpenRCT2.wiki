The following is a list of fields and addresses whose meaning has been identified but are not yet named in the code base. These values are collected here to be committed in regular batches. 

***
## New things
* ride.var_001 identifies the rollercoaster type
* ride.var_140 is the ride intensity level in hundreds (e.g. Intensity of 6.50 is 650)

* peep.1D (peep>pad_14[0x0A]) 8bit integer, states the direction the peep is facing (0x00 South, 0x08 West, 0x10 North, 0x18 East, [ref](http://koala.corsix.org/TH/directions.gif))
* peep.30 - 8 bit integer, colour of t-shirt
* peep.31 - 8 bit integer, colour of trousers
* peep.39/3B/3D - signed 8 bit, growth rates for energy, happiness and nausea respectively (these values get added every 127 ticks, rates change over time) 