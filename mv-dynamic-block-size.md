## Status

* merged to master 
* code complete December 1, 2013
* development started November 12, 2013

## History / Context

**Warning:**  there are some environments where this feature does **not** help performance.  Please review the Notes section for discussion.

The performance of random read operations in leveldb is influenced by many factors.  This branch automates the tuning of leveldb's Options::block_size parameter to maximize random read performance as datasets grow.  The tuning goal is maximize the number of open files in the file cache so that a random read only has to request data from disk, not open a file and read the file metadata and finally read the data from disk.  Random read performance drops rapidly and significantly (at least 50%) once file opens start, a.k.a. file cache thrashing.

