## Status

* merged to master
* code complete September 22, 2013
* development started

## History / Context

leveldb contains two caches per database (Riak vnode):  file cache and block cache.  The user establishes the size of each cache via the Options structure passed to leveldb upon database open.  Riak is a very dynamic user of leveldb.  Riak can a highly variable number of databases open. And Riak can run for long periods of time, using hundreds to thousands of leveldb .sst table files.  Both of these dynamics lead to suboptimal sizing of the two caches since sizes must conform to the worst case, not the most likely.

This branch automates the dynamic sizing of the file cache and block cache 


## Branch description

### pthread exit values
