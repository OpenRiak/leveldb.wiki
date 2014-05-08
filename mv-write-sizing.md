## Status

* merged to master
* code complete May 8, 2014
* development started April 30, 2014


## History / Context

Basho's Riak utilizes the posix memory mapped files for all data written within leveldb.  Google's original code used a fixed 2 megabyte mapping window.  Basho raised this to 20 megabytes to increase write throughput.  The 20 megabyte size created two problems:

1. Each database / vnode held at least two files open:  manifest file and recovery log file.  Each file allocating 40 megabytes of memory space.  A server with 64 vnodes plus 64 anti_entropy vnodes would allocate 5 gigabytes of space.  It is unlikely that physical RAM is actually allocated to all 5 gigabytes at a time, but that memory still must be assumed to safely calculating memory available for file and block caches.

2. Riak's anti-entropy and 2i features tend to create smaller .sst table files.  The entire 20 megabyte mapping window is always written to disk before truncated to the actual size of data.  The wasted space at the end of the file can represent a large amount of unnecessary disk activity.






## Branch description

### db/db_impl.cc
