## Status

* merged to develop
* code complete December 19, 2013
* development started December 18, 2013

## History / Context

**The first version of this feature is actually implemented in basho/eleveldb.**  eleveldb is Basho's Erlang to leveldb transfer layer.  The feature can and should be implemented in the leveldb layer at some future date.  The eleveldb layer was chosen due to rushed schedule and author's greater familiarity with iterators in that layer (i.e. yet another hack).

This feature is only needed in very rare situations.  Its use strongly discouraged unless the situation absolutely demands it.

We have a test that populates 64 databases (Riak vnodes) with a total of 2 Terabytes of data (2 billion short binary keys with 1K values).  Riak's active anti-entropy (AAE) service scans the growing databases as part of its data protection activities.  The AAE scan uses a leveldb iterator to walk each leveldb an inventory keys for its hash trees.  AAE's iterator has scanned nicely in this scenario with both Riak 1.3 and Riak 1.4.  The problem started with Riak 2.0 where leveldb writes operates much more efficiently and the AAE iterator gets too little time to make progress.





## Branch description
