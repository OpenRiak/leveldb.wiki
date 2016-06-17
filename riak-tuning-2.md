## Summary

The performance tests mentioned below were duplicate in 2016 and resulted in the same throughput numbers.  However, thread names now visible via "top -H -p $(pgrep beam)" lead to different conclusions ... which lead to new, slightly different performance tests and different recommendations.  See this link for details:

xx

The short answer is NUMA has very little to do with performance variances below.  It is Erlang's busy wait logic.  "+S" adjustment is still the best generic solution ("+sbwt" only works here and there).  Recommendation is reduce "+S x:x" by one for every six logic CPUs in the server, e.g.  24 logical CPUs use "+S 20:20", 12 logical CPUs use "+S 10:10", etc.
