## Status

* merged to master - 
* code complete - August 18, 2016
* development started - August 15, 2016

## History / Context

There has been a bug in the eleveldb code that was first seen in the fourth quarter of 2014 on a Riak cluster running on virtual machines in Poland.  The customer moved to a different type of server and the bug went away.  The same bug recently appeared during testing of new functionality for the Riak 2.2 release.  This time the investigation actually found the likely cause.

The bug is manifested within eleveldb's c_src/refobjects.cc routine ErlRefObject::RefDec().  The last block of that routine contains an assert().  The assert() was left by mistake.  It was originally used to help debug the interaction of multiple objects containing references to an iterator object that was closing.  leveldb's Makefile contains the necessary build commands to disable assert() in production builds.  eleveldb's build process, controlled by rebar tool, does not have the same disable commands.  Therefore this assert() in refobjects.cc is live in production.  This assert() is what triggered both in 2014 and recently with Riak 2.2 testing.

There is no verification test at the time of this writing.  The believed bug cause is a few lines above the assert.  The original code was:

<pre>
    if (flag)
        RefObject::RefDec();
    else
        cur_count=0;
</pre>

RefObject::RefDec() has the potential to delete the current object if its decrement brings the reference count to zero.  And the code block below this one could also delete the current object.  The symptoms suggest that the delete in the RefObject::RefDec() is occurring, thus the assert() is firing because the heap has been reused before reaching the assert.  The correction employs a new function RefObject::RefDecNoDelete() which will never delete the current object.

The above thread sequencing was difficult to define.  The first approach to this bug was to begin adding better memory fencing for the ErlRefObject and RefObject reference counting.  Paul Place previously noted that the code was highly dependent upon how compiler optimizations respected the "volatile" attribute of the m_RefCount variable.  Also, both bug reports occurred on virtual machines.  Those machines might have memory consistency issues (just guessing, no proof or references).  Therefore this branch contains changes to the RefObject class and its use to properly use atomic operations that are documented as providing memory fencing.

And finally the branch also contains couple of compiler warning and a user community reported memory leak fixes.

## Branch description

### db/db_impl.cc