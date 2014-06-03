## Status

* merged to master 
* code complete - May 30, 2014
* development started - April 10, 2014


## History / Context

This discussion covers mv-tuning7 branches in **both** the eleveldb repository and the leveldb repository.  Most of the changes / fixes are motivated by Scott Fritchie's fault injection work.  The most notable fix relates to a SEGFAULT error that can occur if Erlang garbage collects its heap before the glibc destructor code completes.  (The discovery of this latter issue required the coupling of Valgrind with the fault injection.)  The "Issues" addressed are:

* [eleveldb Issue #107](https://github.com/basho/eleveldb/issues/107): failure in case C1 is fixed.  Failure in case C4 was moved to eleveldb Issue #112.
* [eleveldb Issue #110](https://github.com/basho/eleveldb/issues/110): we refer to this as the SegFault bug.  The "Invalid write of size 8" is glibc changing the vptr of the C++ object that resides in the Erlang heap.
* [eleveldb Issue #71](https://github.com/basho/eleveldb/issues/71): this issue was addressed to properly correct eleveldb Issue 110 above.


## Branch description

### Object close and release recoding

The bulk of the changes in eleveldb's mv-tuning7 branch relate to eleveldb Issue #110 mentioned above.  A race condition was unknowingly added in Riak 1.3 when the simple "struct" that was kept within Erlang's heap was replaced with a "class" that contained virtual members.  The memory debugging tool Valgrind noted that an 8 byte region at the base of a believed destroyed object was randomly getting written after Erlang garbage collected.  Debugging of the exact object and memory location by Steve Vinoski suggested that the object's vptr was changing very "late".  Internet search revealed this:

        [Data Race on vptr](http://code.google.com/p/thread-sanitizer/wiki/PopularDataRaces#Data_race_on_vptr)

The situation discussed in the above link completely described the problem.  The eleveldb code was then reworked to keep the C++ class object on the C heap.  Only a pointer to the object exists on the Erlang heap now.

The race condition involved database close operations and iterator close operations.  Both databases and iterators placed their "class" objects within the Erlang heap.  Everything worked fine if the close operation (either database or iterator) initiated via the eleveldb API **and** completely destroyed the object before the Erlang garbage collection reached the object's position in the Erlang heap.  Unfortunately this assumption had the opportunity to fail if the Erlang process managing the database or iterator died.  The assumption could also fail if API complete most, but not all of the glibc destructor code before Erlang's garbage collection reached the object.  This last condition happened to be nicely stimulated by Valgrind.

New close protocol:

* Claim the close: the eleveldb API code now schedules an async thread to perform the actual close work (relates to eleveldb Issue #75 mentioned above).  The "claim" needs to happen during the initial API call to reduce the chance of other threads acting on the close instead of the async thread.
* Perform the close: the winner of the claim performs the close steps.  The close can take significant time and block its thread.  Hence the desire to execute the close on an async thread whenever possible.