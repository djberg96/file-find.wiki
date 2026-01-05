Threading/Fibers will NOT help here because:

* Fast SSD I/O - SSD's have extremely low latency. The filesystem operations are already so fast that thread synchronization overhead exceeds any benefit.

* Filesystem caching - macOS (and perhaps others) aggressively caches directory entries and metadata. After the first pass, everything is in memory.

* Sequential access patterns - Directory traversal is inherently sequential. You need to read a directory before knowing its subdirectories.

* Thread overhead - Creating threads, mutex locks, and context switching add significant overhead (~40-75% slower in our tests).

* GIL limitations - While Ruby releases the GIL during I/O, the actual I/O on SSDs is so fast that threads spend more time fighting for the GIL than waiting on I/O.

In benchmarks, threaded versions were at best about the same, and at worst about 50% slower. IO operations just don't benefit from threads or parallelism, not with modern hardware.