## Status

* merged to develop 
* code complete February 11, 2014
* development started February 7, 2014

## History / Context

This page discusses a third set of tunings made to basho/leveldb as part of the final Riak 2.0 release preparation.

Leveldb memory allocations in Riak 1.x were static.  The allocations included a guess for future allocations that might be necessary if Riak moved additional vnodes (databases) to the current server during runtime.  Riak 2.0 includes leveldb's flexcache feature.  Flexcache dynamically adjust memory allocations between vnodes (databases) during execution.  Yeah!  This allows Riak 2.0 leveldb to use more server memory at any given time for its file cache and block cache.  And to adjust to changes in vnode count, up or down, while continuing to maximize server memory use.

Riak 2.0 testing demonstrated that very large block cache can negatively impact performance under certain loads and hard drive arrays.  The very large block cache opportunity is only now available thanks to flexcache.  The root cause of the performance impact is that the block cache is crowding out memory previously available to the operating system page cache.

This tuning branch puts limits on how large the leveldb block cache can grow.  The limits are based upon estimating optimal page cache allocations versus block cache.  The leveldb file cache growth is **not** limited by the new logic.  A miss against the file cache is more costly than misses against either the block cache or the page cache.

**NOTE:**  The block cache has an underlying design deficiency.  A "fix" would require too much code change and add too much risk at this stage of the Riak 2.0 release.  The design deficiency is that the block cache never actively deletes stale blocks.  leveldb only releases memory allocated to stale blocks once the entire block cache allocation is filled.  The stale blocks can represent data blocks from files that have been erased from the file system and leveldb's accounting.  The stale blocks therefore represent dead memory that could be used by the operating system for more useful things, such as the page cache.  This tuning branch is a hack to mitigate, not solve the design deficiency.
