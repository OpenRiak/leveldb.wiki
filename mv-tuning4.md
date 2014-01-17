## Status

* merged to develop 
* code complete January 16, 2014
* development started January 6, 2014

## History / Context

This page discusses the tunings and fixes made to **both basho/leveldb and basho/eleveldb** as part of the final Riak 2.0 release preparation.

basho/eleveldb is the Erlang to leveldb API.  Two bugs were found in it during the integration testing.  The first related to the asynchronous iterators prefetch logic.  The logic assumed that prefetch was a one pass operation:  pick a starting point, execute prefetch next repeatedly, and close iterator.  The Riak active anti-entropy code (AAE) uses the same iterator with multiple, sequential starting points.  This did not work correctly.  The second bug related to the use of leveldb::ReadOptions pointers being passed within the iterator logic.  The ownership of the allocated ReadOptions was confusing and the allocated memory getting release while the data was still being used.



## Branch description

### basho/leveldb:include/leveldb/options.h
