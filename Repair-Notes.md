# Background

Google's original repair logic works as follows:

* Close the database (a Riak vnode)
* Execute the leveldb repair API
  * Process recovery log, if it exists, creating a new .sst table file
  * Delete the existing MANIFEST file
  * Read through every .sst table file to check for errors (move files with errors to lost/. subdirectory)
  * Create new MANIFEST listing all valid .sst table files in level 0 (zero)
* Open the database
  * The normal compaction logic detects more than four level 0 files and starts a compaction.  The compaction typically includes EVERY .sst table file.  All .sst table files are scanned as part of a multi-file merge.  The result is new .sst table files are created in level 1 and beyond.
  * **NOTE:** leveldb blocks all new writes to the database if there are more than 12 .sst table files.  The block ends once the first, mass compaction of level 0 files completes.