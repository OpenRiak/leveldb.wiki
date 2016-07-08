# Overview

The following changes have been made to branches of leveldb and eleveldb to support the CRDT bigsets prototype. See Russell's [design document](https://github.com/basho-bin/bigsets/blob/master/doc/bigsets-design.md) for more information about CRDT bigsets.

## leveldb:

* **Branch:** rdb/bigset/comparator
* **Custom comparator:** Russell added the bigset-specific comparator class `leveldb::BSComparator` in util/comparator.cc. The comment block before the class declaration provides a good description of the comparator's functionality. This class should be moved to eleveldb when the code is moved from the prototype phase to production.
* **Logging:** Exposed the leveldb `Logger` class to eleveldb by adding the `GetLogger()` method to the `DB` class in include/leveldb/db.h. This is a virtual method that defaults to returning `NULL`; the implementation in the `DBImpl` class (in db/db_impl.h) returns the `options_.info_log` data member.  

    Note that the `Logger` object is typically used by passing it to the `leveldb::Log()` function, defined in util/env.cc.  

    Matthew and I discussed updating `leveldb::Log()` to write to the syslog if the `Logger*` is `NULL`, which may be the case during leveldb initialization or termination.

## eleveldb:

* **Branch:** pp-bigset-streaming-fold-per-elem-ctx
* **Updates to existing code in c_src:**
    * workitems.h and workitems.cc
* **Additions in c_src:**
    * BigsetAccumulator.h and BigsetAccumulator.cc
    * BigsetClock.h and BigsetClock.cc
    * BigsetKey.h and BigsetKey.cc
* **New stuff:**
    * **util directory:**
        * buffer.h
        * erlangUtils.h and erlangUtils.cc
        * stringUtils.h and stringUtils.cc
        * utils.h
        * unit tests in test subdirectory
    * **test directory:**
        * bigsetClock_test.cc
        * bigsetClockValidationTool.cc