## Status
* developer tested code checked-in June 25, 2013
* development started June 20, 2013

## History / Context

Several weeks were spent updating leveldb (primarily db/version_set.cc) to allow multiple levels to contain overlapping table files.  "Overlapping" means that the key range within each file might overlap the key range within another table file at the same level.


## Branch description



