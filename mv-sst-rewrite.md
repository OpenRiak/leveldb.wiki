## Status

* merged to master - 
* code complete - 
* development started - June 24, 2015

## History / Context

Riak is used in commercial environments.  It requires that new features have a method both migrate to a newer version and to revert to a previous version.  This branch contains the skeleton for a new tool that is intended to allow migration and reversion testing.  It is not complete.  It is a skeleton to get testing, measure, and other development rolling.  There will be future branches that add features, such as selecting target compression mode.

As part of its research nature, this branch contains an initial implementation of LZ4 compression.

## Branch Description


### db/version_set.cc, routine UpdatePenalty()
