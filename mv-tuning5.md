## Status

* merged to develop 
* code complete 
* development started 

## History / Context

This page discusses the tunings and fixes made to **both basho/leveldb and basho/eleveldb** as part of the final Riak 2.0 release preparation.

basho/eleveldb is the Erlang to leveldb API.  Two bugs were found in it during the integration testing.  The first related to the asynchronous iterators prefetch logic.  The logic assumed that prefetch was a one pass operation:  pick a starting point, execute prefetch next repeatedly, and close iterator.  The Riak active anti-entropy code (AAE) uses the same iterator with multiple, sequential starting points.  This did not work correctly.  The second bug related to the use of leveldb::ReadOptions pointers being passed within the iterator logic.  The ownership of the allocated ReadOptions was confusing and the allocated memory getting release while the data was still being used.

basho/leveldb changes in the branch are all performance tunings.  There are no known bugs addressed.  Riak 2.0's leveldb contains the hot-threads branch which replaces all the horrible hacks to threads and locks with real code.  The hot-threads worked great on fast disk arrays and required no changes to the write throttle code.  Then we started testing on slow arrays.  Hot-threads was too fast and the write throttle was completely inappropriate (lots of sawtooth throughput graphs).  There are still sawtooth patterns on some heavy loads, but the teeth are smaller and overall throughput greater.

## Branch description
