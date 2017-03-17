# Current Betas


# Overview

*  [Overview and notes about leveldb](wiki/mv-overview) - December 4, 2014
*  [Live code dive for Get and Write operations](http://share.basho.s3.amazonaws.com/talks/BashoTalk-2014-12-12-LevelDB.mp4) - December 12, 2014
*  [Live code dive for Iterators and Compactions](http://share.basho.s3.amazonaws.com/talks/BashoTalk-2014-12-15-LevelDB.mp4) - December 15, 2014
*  [Ricon 2013 presentation for leveldb](https://www.youtube.com/watch?v=vo88IdglU_8) - June 10, 2013

# Branches  

*  [automated split of keys from data for performance](wiki/mv-shadow-tables) - March 11
*  [disable recovery log option (**dangerous**)](wiki/mv-disable-recovery-log) - February 28, 2017
*  [bucket level expiry for Riak - part 2](wiki/mv-bucket-expiry2) - February 6, 2017
*  [more tuning for single databases](wiki/mv-tuning9b) - December 16, 2016
*  [bucket level expiry for Riak - part 1](wiki/mv-bucket-expiry) - November 18, 2016
*  [exclude Riak metadata keys from expiry](wiki/mv-no-md-expiry) - October 26, 2016
*  [adjust rules for non-penalty backlog compactions](wiki/mv-tuning8) - October 22, 2016
*  [dynamic thread swap or not for Erlang writes](wiki/mv-nonblocking-write2) - October 14, 2016
*  [random read performance gain, write throttle correction](wiki/mv-delayed-bloom) - October 6, 2016
*  [expiry iterator bug](wiki/mv-exiry-iter-bug) - August 19, 2016
*  [iterator close double delete fix](wiki/mv-mem-fences) - August 15, 2016
*  [hot backup](wiki/mv-hot-backup) - July 7, 2016
*  [better race condition fix (no semaphore)](wiki/mv-no-semaphore) - July 7, 2016
*  [Rudimentary object expiry - Beta 1](wiki/expiry_beta1) - July 5, 2016
*  [3rd eleveldb prefetch iterator lock-up (no segfault)](wiki/mv-iterator-hot-threads) - June 16, 2016
*  [2nd eleveldb prefetch iterator lock-up (no segfault)](wiki/mv-aae-iterator-hang) - April 15, 2016
*  [timed grooming fix, then disabled](wiki/mv-timed-grooming2) - April 15, 2016
*  [eleveldb prefetch iterator lock-up (segfault)](wiki/mv-aae-segfault) - April 2, 2016
*  [leveldb repair options in eleveldb](wiki/mv-fix-repair-options) - April 1, 2016
*  [basic expiry](wiki/mv-expiry) - March 23, 2016
*  [correct data loss scenario with tiered storage feature](wiki/mv-tiered-recovery-log) - February 29, 2016
*  [establish release capable of processing expiry encoded keys](wiki/mv-expiry-fallback) - February 2, 2016
*  [correct race condition that leads to segfault](wiki/mv-startup-segfault) - January 7, 2016
*  [long overdue cleanup of Makefile](wiki/mv-make-makeover) - January 4, 2016
*  [store compile parameters in leveldb/ldb_config.h](wiki/mv-ldb-config-h) - December 31, 2015
*  [optimize skip list when sequentially loaded](wiki/pp-skiplist-sequential-insert) - August 28, 2015
*  [slight optimization for light to medium workloads](wiki/mv-timed-grooming) - August 20, 2015
*  [warm file cache upon program restart](wiki/mv-cache-object-warming) - July 24, 2015
*  [adjust throttle for better level-2 management](wiki/mv-throttle-5) - June 26, 2015
*  [create sst tool for LZ4 experimentation](wiki/mv-sst-rewrite) - June 24, 2015
*  [restore Google's PickLevelForMemTableOutput()](wiki/mv-initial-level-fix) - June 17, 2015
*  [allow run time enable/disable of performance counters](wiki/mv-perfcounter-disable) - June 17, 2015 
*  [add optimizations for sequential writes and fix bugs](wiki/mv-sequential-tuning) - December 24, 2014
*  [write capacity versus write pacing](wiki/mv-pacing) - July 9, 2014
*  [better performance via dynamic page cache logic](wiki/mv-tuning9) - July 3, 2014
*  [correct async close logic in June 2 mv-tuning7 branch](wiki/mv-iter-close-fix) - June 17, 2014
*  [even more 2.0 tuning, including segfault fix](wiki/mv-tuning7) - June 2, 2014
*  [different mmap sizes for different type files](wiki/mv-write-sizing) - May 7, 2014
*  [clean up db mutex usage](wiki/mv-mutex-cleanup) - May 5, 2014
*  [formalize options for tiered storage](wiki/mv-tiered-options) - April 7, 2014
*  [even more pre 2.0 tuning](wiki/mv-tuning6) - February 13, 2014
*  [more pre 2.0 tuning](wiki/mv-tuning5) - January 30, 2014
*  [pre 2.0 tuning](wiki/mv-tuning4) - January 17, 2014
*  [iterator refresh](wiki/mv-iterator-refresh) - December 20, 2013
*  [fadvise control](wiki/mv-fadvise-control) - December 11, 2013
*  [dynamic block_size](wiki/mv-dynamic-block-size) - November 30, 2013
*  [aggressive delete](wiki/mv-aggressive-delete) - November 14, 2013 **Updated April 6, 2014**
*  [hot threads](wiki/mv-hot-threads) - October 14, 2013
*  [async close fix](wiki/mv-async-close) - October 14, 2013
*  [1.4.2 patch](wiki/1.4.2patch) - October 10, 2013
*  [autosizing caches](wiki/mv-flexcache) - September 22, 2013
*  [valgrind cleanup](wiki/mv-valgrind-cleanup) - August 27, 2013
*  [Portable Spinlocks](wiki/mv-spin-locks) - August 22, 2013
*  [Correct memory leak on database close](wiki/mv-clean-overlaps) - August 9, 2013
*  [Account for time outside of leveldb in write throttle](wiki/mv-throttle-4) - July 24, 2013
*  [Misc. tunings / cleanup](wiki/mv-level-work4) - July 22, 2013
*  [Correct race in write code / improve fadvise code](wiki/mv-sst-fadvise) - July 11, 2013
*  [Clean up throttle code](wiki/mv-riak-1-4-cleanup) - July 9, 2013
*  [Down shift from 3 overlapped levels to 2 overlapped levels](wiki/mv-level-work3) - June 25, 2013
*  [CRC test of compaction reads](wiki/mv-verify-compactions) - June 20, 2013
*  [Random read and FusionIO tuning](wiki/mv-bloom-size-limit) - June 17, 2013
*  [File cache tuning 2](wiki/mv-filecache-tuning2) - May 24, 2013
*  [Repair by Level](wiki/mv-repair-by-level) - May 17, 2013

# Tech Notes

*  [leveldb key format](wiki/key-format) - July 18, 2016
*  [+S x:x to counter Erlang busy wait](wiki/riak-tuning-2) - June 16, 2016
*  [+S x:x in Riak for 20 to 80% increase](wiki/riak-tuning-1) - August 7, 2013 **Conclusions disputed June 16, 2016**
*  [Repair notes](wiki/repair-notes) - July 23, 2013
*  [perf_dump tool](wiki/perf_dump) - June 18, 2013 (Updated Sept 29, 2016 to discuss enable/disable.)

_" ... breadcrumbs to memories lost in beer ..."_  April 9, 2016