## Status

* merged to master 
* code complete December 1, 2013
* development started November 12, 2013

## History / Context

**Warning:**  there are some environments where this feature does **not** help performance.  Please review the Notes section for discussion.

The performance of random read operations in leveldb is influenced by many factors.  This branch automates the tuning of leveldb's Options::block_size parameter to maximize random read performance as datasets grow.