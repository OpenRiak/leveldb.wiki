## Status
* developer tested code checked-in June 25, 2013
* development started June 20, 2013

## History / Context

Several weeks were spent updating leveldb (primarily db/version_set.cc) to allow multiple levels to contain overlapping table files.  "Overlapping" means that the key range within each file might overlap the key range within another table file at the same level.  Google's original implementation only allowed level 0 table files to overlap.  Table files in all other levels are "sorted".  Sorted table files contain a unique, non-overlapping block of keys within all table files of that level.  The benefit of overlapped table files is that they pass through compaction must more quickly and greatly reduce the amount of write amplification in early data life (rewriting of same data).

Realized late in the release cycle the impact of converting level 2 from sorted to overlapped could take an hour or more per server at large installations.  Converting only level 1 from sorted to overlapped is in the 3 to 7 minute range per server.  This was a hurry up branch to make the switch AND retune write throttle accordingly.

## Branch description



