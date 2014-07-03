## Status

* merged to master 
* code complete - July 3, 2014
* development started - June 30, 2014


## History / Context

leveldb's performance is highly influenced by three caches:  file cache, page cache, and block cache.  The file cache is the most important.  leveldb's performance drops 60% or more when the file cache thrashes.  The page cache is the next most important to performance, especially in environments with heavy write loads and frequent accesses to recent write operations.  The block cache is typically helpful, but has the flaw of effectively flushing recent data after a compaction cycle.  The page cache is currently the only way to cover the block cache's flaw.

This branch 