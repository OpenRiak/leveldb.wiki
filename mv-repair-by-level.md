## Status
* development started May 8, 2013

## History / Context

### Google's code

Google's original repair logic performed the following actions:

* delete existing manifest
* create list of all .sst files in the database directory
* open and validate each .sst files
* move bad .sst files to lost/. directory
* create new manifest with remaining good .sst files, all .sst files at level 0
* begin merge compaction of all .sst files upon next open of the database

The above process is technically sound and has none of the edge case discussed subsequently.  However the simultaneous merge of all .sst files is prohibitively slow.  We had a customer with 78,000 .sst files (~140 Gbytes).  The merge compaction was timed while running and projected to complete in 6 weeks.

### Hack #1

The first performance hack was released in Riak 1.2.1. This hack limited the number of .sst files that could participate in a merge compaction.  The file limit was based upon the Options::max_open_files parameter.  The complete merge was therefore chunked instead of processed all at once.

The chunking does create edge cases where newer versions of a key could be hidden by an older version.  The hiding could be temporary, i.e. until all pre-repair .sst files were compacted to level 1 or higher.  The hiding could be permanent (or last a very long time) if the newer version happened to be compacted twice before the older version was involved in a compaction containing both values.

In the example of 78,000 files, the customer had 200 as their max_open_files.  This chunking allowed the complete compaction to occur within 11 hours.  Eleven hours was barely tolerated by the customer, but much better than 6 weeks.  Riak validates data across three instances of a key (each instance in an different database).  Therefore if the edge case occurred, the other two instances (from outside the repaired database) would overrule the older value returned from the repaired database.