## Status

* merged to master - 
* code complete - November 18, 2016
* development started - 11, 2016

## History / Context

This branch is a partial implementation of expiry by Riak bucket types.  It contains the subset of the total design that is sufficient for an immediate customer need.  Subsequent branches will complete the expiry by bucket type feature.

The complete feature is intended for Basho's enterprise edition products, not open source.  Enterprise edition products required paid support.  Therefore a substantial portion of this feature is isolated within the private leveldb_ee repository.  Portions of the feature are also within Basho's eleveldb open source repository.  A successful build of this code requires the mv-bucket-expiry branch from all three repositories:  basho/eleveldb, basho/leveldb, and basho/leveldb_ee.  The term "this branch" refers to the collective set of code changes within all three repositories.




## Branch description

### db/dbformat.cc & .h