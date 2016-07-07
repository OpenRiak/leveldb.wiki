## Status

* merged to master - 
* code complete - 
* development started - 
* concept RFC circulated - July 7, 2016

## History / Context

Basho's "hot threads" thread pool started within eleveldb.  eleveldb is Basho's Erlang to leveldb interface.  Customers and software developers discovered that Erlang's schedulers would sometimes "collapse", take themselves off-line, if the scheduler threads directly executed leveldb operations.  The solution was to have each Get, Write, or Iterate operation pass from the Erlang scheduler thread to an independent thread owned by eleveldb.

The initial implementation of independent threads within eleveldb was a traditional work queue and thread pool design.  A condition variable guarded the work queue.  Each Erlang operation request took ownership of the work queue's mutex, added the work item, then signaled the thread pool (via a related condition variable).  One or more threads from the pool would wake, take ownership of the work queue's mutex, removed the work item, and execute the necessary task.  This implementation worked.  Unfortunately the Get and Write operations were now 20 to 25% slower.  The Iterator operations were 45% slower.  This was not a shippable implementation.

The "hot threads" implementation followed several months of experimentation.  The hot threads implementation was only 5% slower on Get and Write operations.  When combined with Iterator prefetch, the Iterator operations were slightly faster than the original Erlang scheduler thread operations.  By the time Riak 1.4 shipped, there was a net performance gain across all operations due to other improvements outside of threading.

"hot threads" was initially used only with eleveldb.  In the fourth quarter of 2013, the code was cleaned up and copied into leveldb (see https://github.com/basho/leveldb/wiki/mv-hot-threads).  The code review related to the leveldb usage spotted a race condition.  It was possible for a work task to get posted to the work queue and no thread start executing the task.  The fix for the race condition was to create an extra thread based upon a semaphore that was independently notified of every task placed upon the work queue.  Only leveldb's version of hot threads received this fix.  eleveldb's version was not immediately fixed.  Work by @agilesoftware in mid 2015 independently identified the same race condition in eleveldb (see https://github.com/basho/eleveldb/issues/141).  eleveldb's race condition was fixed when both modules, eleveldb and leveldb, began using a single, common code base within leveldb.

The semaphore based correction to the race condition was an expedient solution.  But it was also considered tacky.  And the tackiness began to show itself once Apple's compiler began giving deprecation notices about semaphores.  This branch eliminates the extra semaphore based thread with a cleaner fix to cover the race condition.

### The race condition

The following code is from leveldb's util/hot_threads.cc (release tag 2.0.22), routine HotThreadPool::Submit():

<pre>
      else if (OkToQueue)                                                                                                       
        {                                                                                                                         
            item->m_QueueStart=Env::Default()->NowMicros();                                                                       
                                                                                                                                  
            // no waiting threads, put on backlog queue                                                                           
            {                                                                                                                     
                SpinLock lock(&m_QueueLock);                                                                                      
                inc_and_fetch(&m_WorkQueueAtomic);                                                                                
                m_WorkQueue.push_back(item);                                                                                      
            }                                                                                                                     
                                                                                                                                  
            // to address race condition, thread might be waiting now                                                             
            FindWaitingThread(NULL, true);                                                                                        
                                                                                                                                  
            // to address second race condition, send in QueueThread                                                              
            //   (thread not likely good on OSX)                                                                                  
            if (m_QueueThread.m_ThreadGood)                                                                                       
            {                                                                                                                     
                ret_val=sem_post(m_QueueThread.m_SemaphorePtr);                                                                   
                if (0!=ret_val)                                                                                                   
                {                                                                                                                 
                    syslog(LOG_ERR, "sem_post failed in HotThreadPool::Submit [%d, %m]",                                          
                           errno);                                                                                                
                    gPerfCounters->Inc(ePerfThreadError);                                                                         
                }   // if                                                                                                         
            }   // if                                                                                                             
                                                                                                                                  
            IncWorkQueued();                                                                                                      
            ret_flag=true;                                                                                                        
        }   // else if                                       
</pre>
