## Status

* merged to master - 
* code complete - February 1, 2017
* development started - December 20, 2016

## History / Context

This branch is implements expiry by bucket types (Riak KV) and by table (Riak TS).  The feature is part of Basho's enterprise edition products, not open source.  Enterprise edition products required paid support.  Therefore a substantial portion of this feature is isolated within the private leveldb_ee repository.  Portions of the feature are also within Basho's eleveldb open source repository.  A successful build requires the mv-bucket-expiry2 branch from all three repositories:  basho/eleveldb, basho/leveldb, and basho/leveldb_ee.  The term "this branch" refers to the collective set of code changes within all three repositories.  The term "bucket expiry" refers to this feature as applied to Riak KV's bucket types, simple buckets, and Riak TS's tables.

Bucket expiry is an extension of Basho's global expiry.  Global expiry has three control properties available within Riak's master configuration file riak.conf:

<table>
  <tr><th>Property name</th><th>Default</th><th>Usage</th></tr>
  <tr><td>leveldb.expiration</td><td>off</td><td>"on" to enable expiry subsystem, <br>"off" to disable</td></tr>
  <tr><td>leveldb.expiration.retention_time</td><td>0 (zero)</td><td>0 to disable expiry based upon how long since last written, <br>or duration from write time to expiration</td></tr>
  <tr><td>leveldb.expiration.mode</td><td>whole_file</td><td>"whole_file" to enable leveldb to removed entire files of expired records without compaction, <br>"normal" to require compaction processing to remove expired records</td></tr>
</table>

**Note:**  The leveldb.expiration property within riak.conf is a "master switch".  It must be "on" to enable any bucket specific properties.  leveldb ignores all bucket specific expiry settings if leveldb.expiration is set to "off" within riak.conf.

This branch allows each bucket to also have one or more of the above properties, customized for that bucket.  Any properties omitted at the bucket level assume the property value within riak.conf, or the default if not set directly within riak.conf.