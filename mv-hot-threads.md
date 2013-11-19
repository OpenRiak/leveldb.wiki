## Status

* merged to master November 15, 2013
* code complete 
* development started October 4, 2013

## History / Context

_The initial branch, mv-hot-threads1, contains the second of two fixes first released in the 1.4.2-turner branch.  A second branch, mv-hot-threads2, contains the full implementation discussed here.  Both branches have been merged to master._

Google's original leveldb contained one thread for background compactions and would perform writes to the recovery log from the user's thread.  Google's leveldb stalls the user's thread during a write operation whenever the background compactions cannot keep up with the ingest rate.  Riak runs multiple leveldb database (vnodes).  This compounded the Google stalls such that a stall could hold multiple user write threads for minutes.  Riak has several 60 second timeouts that triggered failure cases due to the stalls.  A few of the failure cases were cascading in nature.  A series of incremental hacks to the original leveldb began in April of 2012.

The success criteria of each hack was based upon two criteria:  did a stall occur and what is the total time to ingest 500 million keys with 1024 bytes of data.  The latter criteria extended over time to 750 million, to 1 billion, and to currently 2 billion keys for Riak 2.0 release.  At the time of each release beginning with Riak 1.2, each hack was known to not stall on the testing platforms and produce incremental improvement to the second criteria.

The Basho leveldb hacks included:

* add a second background thread for writing recovery data, thereby not writing to disk on user thread
* add third thread to specialize in writing memory to level-0 files to shortcut higher level compaction blockage that might creating stalls
* add fourth thread to specialize in merging level-0 files to level-1 to again shortcut higher level compaction blockage that might creating stalls
* create 5 leveldb Env objects, each with 4 background threads, since compaction is largely CPU bound between CRC calculation and Snappy compression, i.e. now 20 background compaction/write threads
* create tiered locks across the 5 Env objects to give disk priority to level-0 file creation and level-1 merging respectively
* predict disk write rate and amount of compaction backlog so as to throttle each Write operation proportionally without causing a stall
* prioritize the work queues for level-0 and general compactions to do the most critical compactions first




## Branch description

### blah