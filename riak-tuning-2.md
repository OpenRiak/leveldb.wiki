## Summary

leveldb added thread naming when running Linux.  This allowed direct viewing of thread activity via the command line tool "top", e.g. "top -H -p $(pgrep beam)".  The shock was that leveldb and its Erlang interface eleveldb used very little CPU time.  Erlang scheduler threads ran a constant 75 to 95% of each CPU's time (Erlang release R16B02).  A quick review with linux's "perf top" tool showed that 10 to 30% of the total server time was spent in the Erlang routine "scheduler_wait".

"scheduler_wait" is Erlang's busy wait routine.  The scheduler threads do nothing but spin, waiting for a new message (event) to process.  The CPU time spent spinning could often be put to better use by leveldb, network / disk drivers, and other external programs such as Solr/yokozuna.

The obvious solution was to use Erlang's "+sbwt" parameter to lower the busy wait spin time.  Performance results with both "+sbwt none" and "+sbwt very_small" tended to actually reduce overall throughput. Some workload and/or disk arrays benefitted from "+sbwt", but not in a consistent manner to generically recommend using "+sbwt".

The "+S" parameter was consistently equal or better compared defaults.  Recommendation is reduce "+S x:x" by one for every six logic CPUs in the server, e.g.  24 logical CPUs use "+S 20:20", 12 logical CPUs use "+S 10:10", etc.

