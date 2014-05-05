The following is a list of fields and addresses whose meaning has been identified but are not yet named in the code base. These values are collected here to be committed in regular batches. 

***
## New things

* The last two bytes in the `rct_peep_thought` struct contain a time counter for each thought
* Peep C4 has something to do with making peep go to locations. If set to 0 they all head to your first ride.

* Ride variables:
  * var_124 and var_126 keep track of customers per hour in some way. Possibly historical data?