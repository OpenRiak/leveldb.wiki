## Status

* merged to master - 
* code complete - August 18, 2016
* development started - August 15, 2016

## History / Context

There has been a bug in the eleveldb code that was first seen in the fourth quarter of 2014 on a Riak cluster running on virtual machines in Poland.  The customer moved to a different type of server and the bug went away.  The same bug recently appeared during testing of new functionality for the Riak 2.2 release.  This time the investigation actually found the likely cause.

The bug is manifested within eleveldb's c_src/refobjects.cc routine ErlRefObject::RefDec().  The last block of that routine contains an assert().  The assert() was left by mistake.  It was originally used to help debug the interaction of multiple objects containing references to an iterator object that was closing.  leveldb's Makefile contains the necessary build commands to disable assert() in production builds.  eleveldb's build process, controlled by rebar tool, does not have the same disable commands.  Therefore this assert() in refobjects.cc is live in production.  This assert() is what triggered both in 2014 and recently with Riak 2.2 testing.



## Branch description

### db/db_impl.cc