## Status
* development started July 22, 2013

## History / Context

This branch is a collection of little changes.  All are subtle changes that help smooth latencies.  No big performance gains.

* remove aae side step
* finish mv-sst-fadvise via FADV_RANDOM support
* make read access to perf_counters more size tolerant
* extend bloom2 prime number table
* remove read/write locks
* InsertQueue0 code (maybe, prioritizes general compactions by penalty ... might wait for rethreading)


## Branch description
