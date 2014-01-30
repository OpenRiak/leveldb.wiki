## Status

* merged to develop 
* code complete 
* development started 

## History / Context

This page discusses a second set of tunings and fixes made to basho/leveldb as part of the final Riak 2.0 release preparation.

The previous tuning branch, mv-tuning4, raised the compaction threshold count from 4 to 6 for overlapped .sst table files in levels 0 and 1.  The gLevelTraits table at the top of db/version_set.cc was adjust accordingly.  This branch further adjusts the gLevelTraits table based upon execution results on various hardware platforms and analysis of leveldb's LOG files.  Baseline tests indicate these new adjustments reduce the write amplification in specific tests from 6 to 4 … improving ingest speed and overall throughput.

2i testing showed that the new aggressive delete feature interacted poorly with 2i.  Specifically the compactions triggered in levels 0 and 1 by aggressive delete had a horrible impact on overall leveldb performance.  This branch restricts aggressive delete to levels 3 and above.


## Branch description