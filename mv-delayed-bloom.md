## Status

* merged to master - 
* code complete - 
* development started - 

## History / Context

This branch began as a single purpose branch to address a random read performance opportunity that became obvious during the [dynamic block size](http://duh) work.  Then the testing of this random read change uncovered a problem with the write throttle during heavy loads.  Both issues are addressed within this branch.


## Branch description