## Status

* merged to master - 
* code complete - December 24, 2014
* development started - December 19, 2014

## History / Context

Basho has invested much time into improving leveldb for large write volumes hitting many databases (vnodes) simultaneously.  Two recent customer issues pointed out that some time needed to be invested into when a single database (Riak vnode) receives a large write volume.  This situation commonly occurs during a Riak handoff operation.

This branch also contains fixes for a couple of minor bugs noticed during development.

## Branch Description

The branch contains four independent changes, but all related to the customer issue:

* Create alternate throttle value for single vnode usage
* Restore the IsTrivialMove() function so that some compactions are simply renames
* Correct Options::mmap_size usage so that write_buffer is not forced to 20Mbytes all the time
* Implement concept of mv-compress-bypass branch in current code to eliminate compression attempts known to fail

### db/version_set.h

The WriteThrottleUsec() function changed.  Previously it only used GetThrottleWriteRate(), published by the write throttle, to determine the amount of wait time to apply to each Write() call.  GetThrottleWriteRate() returns "1" whenever it believes there is sufficient write capacity across all open databases (vnodes).  That rate is not useful if a single database is getting heavy traffic.  The routine now looks to GetUnadjustedThrottleWriteRate() whenever a throttle is needed and GetThrottleWriteRate() returns "1".

### util/hot_threads.cc & .h

These two sources files changed in support of the added GetUnadjustedThrottleWriteRate().  The existing routine, GetThrottleWriteRate(), returns a value that is based upon both how long it takes to write a key and how much compaction work is backlogged across all open databases (vnodes).  The latter part of the value is an adjustment to allow for compaction capacity that is not being used.  The adjustment is not appropriate from the perspective of a single database (vnode) that is getting heavily impacted while others are not.  The new function returns the value from only the first half of half of the calculation, how long it takes to write a key.

### db/version_set.cc

Compaction::IsTrivialMove() is again active. This function controls whether or not a compaction might actually be executed as a rename instead of a complete reread and write of the .sst table file.  There were some imagined error cases with moving levels into directories and with tiered storage that caused doubts about using this function.  Those doubts are addressed in this branch, so the function is active again.

Related to IsTrivialMove()'s activation is a simplification made to Version::GetOverlappingInputs().  Levels 0 and 1 allow the key ranges of their respective .sst table files to overlap.  GetOverlappingInputs() now forces all .sst tables files within an overlap layer to participate in the next compaction, without regard to how their keys do or do not overlap.  This is especially important for performance where sequential data never creates overlapping key space within the overlap levels.

