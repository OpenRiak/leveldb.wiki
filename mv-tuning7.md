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

### Object close and release recoding

The bulk of the changes in eleveldb's mv-tuning7 branch relate to eleveldb Issue #110 mentioned above.  A race condition was unknowing added in Riak 1.3 when the simple "struct" that was kept within Erlang's heap was replaced with a "class" that contained virtual members.  The memory debugging tool Valgrind randomly noted that an 8 byte region at the base of a believed destroyed object was getting written after Erlang garbage collected its heap.  Debugging of the exact object and memory location by Steve Vinoski suggested that the object's vptr was changing.  Internet search revealed this:

  [Data Race on vptr: code.google.com](http://code.google.com/p/thread-sanitizer/wiki/PopularDataRaces#Data_race_on_vptr)



