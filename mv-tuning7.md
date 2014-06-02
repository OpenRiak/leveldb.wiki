## Status

* merged to master 
* code complete - May 30, 2014
* development started - April 10, 2014


## History / Context

This discussion covers mv-tuning7 branches in **both** the eleveldb repository and the leveldb repository.  Most of the changes / fixes are motivated by Scott Fritchie's fault injection work.  The most notable fix relates to a SEGFAULT error that can occur if Erlang garbage collects its heap before the glibc destructor code completes.  (This latter issue required the coupling of Valgrind with the fault injection.)





## Branch description