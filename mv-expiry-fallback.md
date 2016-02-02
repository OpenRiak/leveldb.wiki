## Status

* merged to master - 
* code complete - 
* development started - January 25, 2016

## History / Context

Basho intends to extend Google's leveldb key encoding to enable multi-featured data expiry.  The new key encoding will not be recognizable by Google's original code.  A newly encoded key will appear as data corruption to Google's original code and not return its value.  This creates an implied data loss scenario should the customer be required to rollback from an expiry enabled release to a prior non-expiry enabled release.

Basho will provide a reformat tool that is capable of processing all leveldb .sst table files to remove the new expiry key encoding.  But said tool will require a customer to take their systems offline and potential process terabytes of data.  Most production environments are very time sensitive and will likely already be under pressure if something occurred that is requiring a rollback.

This branch creates a safety net.  It does not create new expiry keys.  But it can process the keys and properly return their data.  In some instances, it will also reformat the expiry keys back to normal keys.  The reformatting is a side effect.  There is no active action to reformat keys.

Once this branch is established in a stable customer release, then Basho will be able to safely deploy the new expiry features knowing the customer has a safety net.  

## Branch Description

### db/db_impl.cc

