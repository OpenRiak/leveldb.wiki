## Status

* merged to master - 
* code complete - August 6, 2016
* development started - July 22, 2016
* concept RFC circulated - July 7, 2016

## History / Context

Basho has previously relied upon various external methods for creating hot backups of the leveldb .sst table files.  All of the solutions to date shared two problems:

* the MANIFEST file was wrong and a leveldb "repair" operation was necessary before using the backup, and
* there could be .sst table files present that were incomplete output from an active compaction and they were therefore corrupt.

The leveldb repair operation addressed both problems.  But the repair could take tens of minutes to hours on terabyte size datasets.

This branch addresses both problems.  It creates "ready to run" backup images.

The user has the choice of removing a backup image, or leaving it in place.  Images left in place use Unix hard links to tie the same physical .sst table file to one or more backup directories.  This reduces the total backup disk usage for databases that contain large amounts of static data.

## Usage

### Trigger

The initial open source release of this branch uses an external trigger to initiate a hot backup.  The expectation is that later a riak-admin command will be able to initiate the process across all Riak nodes.  The external trigger is sufficient for non-Riak users and Riak users willing to initiate backups via cron job or similar operations methodology.

The external trigger is the creation of the file /etc/riak/hot_backup.  leveldb has an independent thread that cycles every 60 seconds.  It will detect the file upon its next cycle and initiate the backup.  leveldb erases the file /etc/riak/hot_backup upon completing the backup of all open databases (vnodes).  For Riak, this implies all user vnodes, AAE vnodes, and management vnodes such as cluster data.

The user has a choice once /etc/riak/hot_backup disappears:  either leave the backup in place, or copy the backup elsewhere and remove the copy from the production system.  

Restated:  the /etc/riak/hot_backup file is a one-shot trigger.  The user creates it.  leveldb performs one backup of all open databases.  leveldb erases the file.  Nothing happens again until the user creates the file again.

### Backup actions

Basho's leveldb hot backup manages up to five backup images.  The hot backup creates a series of directories within each leveldb database (Riak vnode):  backup, backup.0, backup.1, backup.2, backup.3, and backup.4.  Each new backup request renames the existing directories to next higher number, deleting the old backup.4, and placing the new backup in directory "backup".  Tiered storage configurations have the same directories on both the fast and slow tier.

hot backup then creates a parallel directory structure for the sst_? directories within the "backup" directory.  This completes the setup phase.

hot backup then:

* momentarily pauses Write operations to ensure the current write buffer completely flushes to disk,
* notes leveldb's sequence number at this point, grabs the current Version object (a snapshot), and enables Write operations,
* creates a MANIFEST file and CURRENT file in the backup directory based upon the snapshot,
* creates hard links in backup directory's sst_? directories to needed .sst files in live sst_? directories,
* and copies LOG file "as is" to backup directory (LOG may contain events beyond backup initiated time).

### Limitations

* This backup method does **NOT** guarantee consistency across Riak vnodes and/or Riak AAE data.  The vnodes and their AAE data are _close_ in time.  But standard Riak AAE and read repair logic will create reasonable consistency.  The only backup that guarantees full consistency across all vnodes and AAE data requires Riak shutdown and a backup of the static files.

* Riak handoff and other vnode move operations do **NOT** move backup data.  This is intentional.  Similarly, the backup data is **NOT** deleted from the source node during Riak handoff or other vnode move operation.  Again, this is intentional.