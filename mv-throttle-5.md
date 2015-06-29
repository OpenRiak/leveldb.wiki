## Status

* merged to master - 
* code complete - June 29, 2015
* development started - June 26, 2015

## History / Context

The write throttle in Basho's edits to leveldb is an ongoing learning and tuning experience.  This branch adds subtle tunings to a larger change create in branch mv-sequential-tunings.

The write throttle gradually slows user write requests when leveldb's compactions are falling behind.  The compactions fall behind when more user write requests accumulate in lower levels without being merged into higher levels.  The worst case scenario is when one of two conditions occur that cause Google's original write logic to stall (block all writes) until compactions catch up.  Basho's write throttle incrementally delays user write requests to give compactions time to catch up without causing sudden blockage of all writes.

Google divides the "levels" into two types:  overlapping and sorted.  Google's original leveldb allows .sst table files in level-0 to have overlapping key ranges.  Any given key can be present in one or more of the .sst table files in level-0.  Levels 1 through 6 are sorted.  Each .sst table file in a given level must contain a unique, contiguous key range.  A given key can only exist in one possible file within each level.  A key can exist once in every level-1 through level-6.  Only the key in the lowest level is considered "current".

Basho previously redefined both level-0 and level-1 to be overlapping levels.  This change increased compaction performance by gathering a larger byte count of keys in overlapping files before merging them with the first sorted level, now level-2.  Basho's nickname for level-2 is the "landing level":  all keys land on level-2 in sorted order for the first time.

This branch tunes how Basho's leveldb accounts for compaction backlog via write throttle penalties.  The write throttle, as applied to each user's write request, has two components:  estimated write speed per compaction key and number of compactions backlogged.  util/throttle.cc provides the current write speed estimate as smoothed over the last hour.  db/version_set.cc estimates each vnode's (leveldb database's) compaction backlog via penalty values assigned in VersionSet::UpdatePenalties().  This branch modifies VersionSet::UpdatePenalties().

This branch's performance optimization is simple:  increase the penalty values for excess accumulation of files in level-1 and level-2.  The penalty increase slows incoming user write requests, giving the background compaction routines more time to process the excess accumulations.  There is a measurable, longterm performance improvement when the compactions operations from level-1 to level-2 (landing level) deal with smaller accumulations of files.  Overall write throughput increases over 10% on certain test loads.  There is some increase in worst case latencies, but not in average or 95% range.

## Branch Description


### include/leveldb/perf_counter.h
