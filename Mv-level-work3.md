## Status
* developer tested code checked-in June 25, 2013
* development started June 20, 2013

## History / Context

Several weeks were spent updating leveldb (primarily db/version_set.cc) to allow multiple levels to contain overlapping table files.  "Overlapping" means that the key range within each file might overlap the key range within another table file at the same level.  Google's original implementation only allowed level 0 table files to overlap.  Table files in all other levels are "sorted".  Sorted table files contain a unique, non-overlapping block of keys within all table files of that level.  The benefit of overlapped table files is that they pass through compaction must more quickly and greatly reduce the amount of write amplification in early data life (rewriting of same data).

Realized late in the release cycle the impact of converting level 2 from sorted to overlapped could take an hour or more per server at large installations.  Converting only level 1 from sorted to overlapped is in the 3 to 7 minute range per server.  This was a hurry up branch to make the switch AND retune write throttle accordingly.

## Branch description

There are four distinct changes made as part of this branch.  They are discussed separately:

### Shift from 3 overlapped levels to 2 overlapped levels

Code changes are isolated to db/dbformat.h and db/version_set.cc.  db/dbformat.h contains a constant kNumOverlapLevels.  This need to be adjusted from 3 to 2.  Similarly, there is a big table of level attributes at the top of db/version_set.cc.  This table need adjustment too.  The table adjustments both change the m_OverlappedFiles flag and retune many level parameters because of the overlap change.

Yes, it should be possible to get rid of the kNumOverlapLevels constant now that db/version_set.cc/.h contain a IsLevelOverlapped() accessor.  But that cleanup is for another day.

### Pause database open until overlapped levels are ready


### Throughput changes

(Finalize(), Write(), and PrioritizeWrites())


### Compiler sign versus unsigned warnings



