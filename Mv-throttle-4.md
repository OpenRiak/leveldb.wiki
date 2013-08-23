## Status

* development started July 24, 2013

## History / Context

The write throttle was always adjusted in a rush.  One of its known weaknesses is that the amount of wait applied to a given Write() call did not account for the amount of time passed since the previous call.  This bad accounting causes over-throttling in long running, heavy Write loads (and/or slow drive arrays).  This branch addresses the accounting problem.

## Branch description

The DBImpl::Write() function within db/db_impl.cc contains the timed wait portion of the write throttle.  This branch 