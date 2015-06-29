## Status

* merged to master - 
* code complete - June 17, 2015
* development started - June 17, 2015

## History / Context

Google's Version::PickLevelForMemTableOutput() routine was not beneficial to Riak's heavily random write loads.  In fact, it got in the way of some early development ideas and performance research.  Therefore it was disabled in Basho's version of leveldb long ago.  Now Basho is examining sequential key loading in both traditional Riak handoff and new features.  The routine does provide modest benefit if made aware of Basho's other leveldb additions such as multiple overlap levels and tiered storage.  This branch reactivates the routine.


## Branch Description

Only Version::PickLevelForMemTableOutput() (db/version_set.cc) contains "new code".  The remainder of the changes in this branch are updates to unit test programs to account for the reactivation of the routine.

### include/leveldb/perf_counter.h
