## Status

* merged to master 
* code complete - July 3, 2014
* development started - June 30, 2014


## History / Context

leveldb's performance is highly influenced by three caches:  file cache, page cache, and block cache.  The file cache is the most important.  leveldb's performance drops 60% or more when the file cache thrashes.  The page cache is the next most important to performance, especially in environments with heavy write loads and frequent accesses to recent write operations.  The block cache is typically helpful, but has the flaw of effectively flushing recent data after a compaction cycle.  The page cache is currently the only way to cover the block cache's flaw.

Basho's leveldb has used static rules for which files get directed to the page cache and which do not.  This branch makes the rules dynamic based upon current memory usage.  Memory available to the block cache is implicitly diverted to page cache.  "Implicitly diverting" means that the block cache will restrict its size to leave room in the operating system for more page cache memory.

The posix_fadvise() function is the tool for directing newly written data into the operating system's page cache or directly to disk.  The previous static rules always sent level 0 and level 1 files to the page cache, all other files directly to disk.  The static rules were suboptimal in two situations:  systems with large physical RAM to vnode (database) ratios, and systems with small physical RAM to vnode (database) ratios.  Hence, almost all situations were suboptimal.  The static rules compromised in favor of simple code over higher performance.

This mv-tuning9 branch adds one function that estimates the impact of sending the next compaction file into the page cache versus sending it directly to disk.  The function selects the upcoming file to go to the page cache only if all current files at the lower, higher volatility levels can already fit within the page cache.
The function takes the amount of RAM currently allocated to the block cache and compares it to the total file size of all current files in the lower levels.  Only if there is available space does the new file go directly to the page cache.