## Status

* merged to master - 
* code complete - 
* development started - 
* concept RFC circulated - July 7, 2016

## History / Context

Basho's "hot threads" thread pool started within eleveldb.  eleveldb is Basho's Erlang to leveldb interface.  Customers and software developers discovered that Erlang's schedulers would sometimes "collapse", take themselves off-line, if the scheduler threads directly executed leveldb operations.  The solution was to have each Get, Write, or Iterate operation pass from the Erlang scheduler thread to an independent thread owned by eleveldb.

The initial implementation of independent threads within eleveldb was a traditional work queue and thread pool design.  A condition variable guarded the work queue.  Each Erlang operation request took ownership of the work queue's mutex, added the work item, then signaled the thread pool (via a related condition variable).  One or more threads from the pool would wake, take ownership of the work queue's mutex, removed the work item, and execute the necessary task.  This implementation worked.  Unfortunately the Get and Write operations were now 15 to 20% slower.  The Iterator operations were 45% slower.  This was not a shippable implementation.

