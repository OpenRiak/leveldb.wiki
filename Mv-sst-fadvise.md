## Status
* development started July 11, 2013

## History / Context

posix_fadvise() calls were added in haste during the Riak 1.2 development cycle.  This was long before there was a good understanding of how leveldb's file operations interacted.  The mv-sst-fadvise branch cleans up the usage of posix_fadvise().  Better posix_fadvise() leads to better Linux page cache management and more consistent latencies on disk operations.

A race condition was found during the work on this branch.  It is theoretically possible for a new .sst table file to close before all write operations completed.  To make matters worse, the write operations happen on a background thread that has no way to communicate with Google's logging mechanism.  This branch both eliminates the race condition and forces error reporting to syslog and the performance counters.  Note:  there are no known instances of this race condition actually occurring, but there is no way to really know that it never did occur.

## Branch description

