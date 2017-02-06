## Status

* merged to master - 
* code complete - February 1, 2017
* development started - December 20, 2016

## History / Context

This branch is implements expiry by bucket types (Riak KV) and by table (Riak TS).  The feature is part of Basho's enterprise edition products, not open source.  Enterprise edition products required paid support.  Therefore a substantial portion of this feature is isolated within the private leveldb_ee repository.  Portions of the feature are also within Basho's eleveldb open source repository.  A successful build requires the mv-bucket-expiry2 branch from all three repositories:  basho/eleveldb, basho/leveldb, and basho/leveldb_ee.  The term "this branch" refers to the collective set of code changes within all three repositories.
