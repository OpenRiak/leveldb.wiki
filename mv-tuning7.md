## Status

* merged to master 
* code complete - May 30, 2014
* development started - April 10, 2014


## History / Context

This discussion covers mv-tuning7 branches in **both** the eleveldb repository and the leveldb repository.  Most of the changes / fixes are motivated by Scott Fritchie's fault injection work.  The most notable fix relates to a SEGFAULT error that can occur if Erlang garbage collects its heap before the glibc destructor code completes.  (This latter issue required the coupling of Valgrind with the fault injection.)  The "Issues" addressed are:

* [eleveldb Issue #107](https://github.com/basho/eleveldb/issues/107): failure in case C1 is fixed.  Failure in case C4 was moved to eleveldb Issue #112.
* [eleveldb Issue #110](https://github.com/basho/eleveldb/issues/110): we refer to this as the SegFault bug.  The "Invalid write of size 8" is glibc changing the vptr of the C++ object that resides in the Erlang heap.
* [eleveldb Issue #71](https://github.com/basho/eleveldb/issues/71): this issue had to be addressed to proper correct eleveldb Issue 110 above.





## Branch description