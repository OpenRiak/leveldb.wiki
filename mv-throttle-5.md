## Status

* merged to master - 
* code complete - June 29, 2015
* development started - June 26, 2015

## History / Context

The write throttle in Basho's edits to leveldb is an ongoing learning and tuning experience.  This branch adds subtle tunings to a larger change create in branch mv-sequential-tunings.

The purpose of the write throttle is gradually slow user write requests when leveldb's compactions are falling behind.  The compactions fall behind when more user write requests accumulate in lower levels without being merged into higher levels.  The worst case scenario is when one of two conditions occur that cause Google's original write logic to stall (block all writes) until compactions catch up.  Basho's write throttle incrementally delays user write requests to give compactions time to catch up without causing sudden blockage of all writes.

## Branch Description


### include/leveldb/perf_counter.h

