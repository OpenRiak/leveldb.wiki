## Status

* merged to master - 
* code complete - December 24, 2014
* development started - December 19, 2014

## History / Context

Basho has invested much time into improving leveldb for large write volumes hitting many databases (vnodes) simultaneously.  Two recent customer issues pointed out that some time needed to be invested into when a single database (Riak vnode) receives a large write volume.  This situation commonly occurs during a Riak handoff operation.

This branch also contains fixes for a couple of minor bugs noticed during development.

## Branch Description

The branch contains four independent changes, but all related to the customer issue:

* Create alternate throttle value for single vnode usage
* Restore the IsTrivialMove() function so that some compactions are simply renames
* Correct Options::mmap_size usage so that write_buffer is not forced to 20Mbytes all the time
* Implement concept of mv-compress-bypass branch in current code to eliminate compression attempts known to fail



### util/hot_threads.cc & .h

### db/version_set.cc
