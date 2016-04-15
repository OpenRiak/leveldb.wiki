## Status

* merged to develop - April 5, 2016
* code complete - April 9, 2016
* development started - April 8, 2016

## History / Context

_This is a discussion of changes made to eleveldb, Basho's Erlang to leveldb interface.  Tradition is to place changes to either in this wiki._

This is a continuation of previous work here:  

    https://github.com/basho/leveldb/wiki/mv-aae-segfault

As mentioned within the wiki link above, the reuse of an iterator after it reached the end of the key space was never tested.  This branch corrects the negotiation of whether the Erlang thread or the eleveldb worker thread sets an essential iterator management flag.  Without this correction it is possible for Erlang thread to overwrite the worker thread's action which leads to Erlang waiting forever for another iterator entry that will never arrive.

## Branch Description