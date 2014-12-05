## Summary

This wiki entry contains notes concerning internal structures and functions within Google's leveldb.  The notes are not authoritative.  They are based upon impressions and research. 

### Key space

leveldb is by definition a key/value store.  It has to track every key in a manner that allows any key to be retrieved at any time in the future.  leveldb access a requested key via a logical search tree.  This search tree has four layers.  

The first layer is the "manifest".  Every table file that contains key/values has an entry in the manifest.  The manifest entry tracks the first and last key contained in each table file.  The manifest keeps the table file entries in one of seven sorted arrays.  Each of the seven arrays represents one "level" of table files.  A user request for a key causes leveldb to check each table file, by level, that overlaps the target key.  leveldb searches each potential table file, level by level, until the first yields an exact match for requested key.

The second layer of the search tree is a table file's file level index of keys.  This index is part of the table file's metadata which is located at the end of the physical data file.  The index contains one entry for each logical data block within the table file.  The entry represents the last key in the block.  leveldb performs a binary search to locate a candidate data block.  It reads the candidate data block from the file.

The third layer is the restart index that is part of each data block.  The restart index is located at the end of the data block.  The restart index contains a subset of keys contained in the block.  Each key in the subset includes an offset for where it is located within the data block.  leveldb performs a binary search of the restart index to locate the nearest key to the user's requested key.

The fourth layer is simply a list of key/values in sorted order within a data block.  leveldb now performs a linear search of the key/values to see if the user's requested key exists.
