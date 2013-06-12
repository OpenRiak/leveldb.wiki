## Status
* developer tested code checked-in June 11, 2013
* development started June 5, 2013

## History / Context

### Problem 1:  2i_slf_stressmix

2i_slf_stressmix is a common basho_bench used to verify features in Riak.  It always produced some timeout errors: forty to fifty in a 5 hour test.  The errors increased to the thousands when executed on a machine with a FusionIO card instead of SATA / SCSI drives.  This was a recent discovery

### Problem 2:  bloom filters are huge on 2i data

Bloom filters are stored as part of every sst file's metadata.  They are typically small, less than 20k on a 300Mbyte file.  However, files that contain mostly 2i data have bloom filters that are 5 to 10Mbyte.  This large size makes a random "Get" operation take a long, long time due to the amount of meta data (bloom filter) that must be read and CRC32 tested.

### Problem 3:  recent changes intentionally disabled grandparent tests

Google does not document the intent behind several section of their leveldb code.  There was a problem where the grandparent code would create many little files.  Why?  The impact of the small files is that they would take up a full file handle as accounted by the max_open_files.  This seemed inefficient.