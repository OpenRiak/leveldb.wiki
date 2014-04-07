## Status

* merged to master
* code complete April 7, 2013
* development started April 6, 2014

## **WARNING!**

* **This initial implementation does NOT automatically migrate data from a non-tiered configuration to a tiered configuration.**
* **This initial implementation does NOT detect changes in tiered option parameters and migrate data from old configuration to new configuration.**

The user must stop leveldb / Riak node and **manually** move leveldb .sst table files from one configuration to another.  There is no manual activity required if starting a fresh database with the tiered configuration.

## History / Context



## Branch description

