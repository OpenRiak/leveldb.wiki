## Status

* merged to master - 
* code complete - January 5, 2016
* development started - January 4, 2016

## History / Context

Basho initially intended to use leveldb purely as a third-party storage library.  There was no desire to invest for long term maintenance or development.  Therefore there was no need to invest time in adapting Google's "build once" Makefile into something more appropriate to an active development usage model.  Yet ongoing development kept creeping into various Riak release plans.  This branch is an acknowledgement that Basho is going to continue to invest development time into Google's leveldb.  This branch makes the following enhancements to the existing make process:

* Create full dependency files to simplify rebuilds during development
* Add explicit "debug" and "prof" targets to eliminate need to edit the Makefile (and accidentally check the modifications into git)
* Produce the shared and static libraries build from same object files to reduce make execution time
* Build the test and tool executables build from libraries to reduce make execution time
* Use static linking of snappy on Linux platforms for tools executables to simplify distribution of the tools with Riak

## Branch Description

### .gitignore

