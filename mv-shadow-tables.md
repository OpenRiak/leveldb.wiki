## Status

* merged to master -
* code complete - 
* development started - March 11, 2017

## History / Context

Traditional databases often split content into index files and data files.  MySql's MYISAM did this.  Faircom's Ctree low level function did this too.  And Riak's secondary indexes (2i) are essentially doing the same thing by creating a second key (index) that simply points to the primary key and its data.  Google's leveldb keeps keys (indexes) and data together.  This works reasonably well for sorted data but causes extra write volume with unsorted data.  

A test with unsorted keys with 800 bytes data values took 20 hours with Basho's shipping leveldb.  A quick implementation that split the keys from the values reduced the time to 10 hours.  A second, completely different test wrote unsorted keys with 10 kilobyte values into Riak for 3 hours.  The number of keys written within the time limit doubled with the quick implementation.

This investigation was inspired by Martin Sumner's work creating a new database engine called ["leveled"](https://github.com/martinsumner/leveled).
## Branch description

### include/leveldb/options.h & util/options.cc
