This document describes ways to tune hamsterdb for higher performance.
It is not complete and will be extended over time. Every application is
different, and therefore it is difficult to give general rules for
optimizations. If you want to squeeze out the last few percents of
performance, it is absolutely necessary to write a benchmark which
mimicks the behaviour of your application and allows you to test the
various hamsterdb settings. Or use `ham_bench`, a tool which was exactly
created for this purpose (see [[Evaluating and Benchmarking]]).

### Cache size

Try to come up with a cache size that is big enough that the working set
of the index fits into the cache. Again, it is helpful if you create a
benchmark application to figure out which size is the best for you.

### Memory Mapped files

Memory mapped pages are a limited resource in your system. The
implementation prior to 2.1.0 was inefficient, and huge caches with
several hundred megabytes often depleted system resources. In 2.1. 0 and
later this will not happen.

### Key size

Keep keys as small as possible. The more keys fit into a database page,
the less I/O is required. You can set the keysize with
\`HAM*PARAM*KEY\_SIZE\` when creating a new Database. A fixed length key
size is more efficient than variable length keys.

### Key type

Better than specifying a key size is to specify the actual key type -
use `HAM_PARAM_KEY_TYPE` in `ham_env_create_db`. These key types allow a
more dense btree layout, saving I/O and optimizing for CPU caches. Also,
the compare function is inline and does not require a callback function,
further improving performance.

### Record size

If all your keys have the same record size then also specify
`HAM_PARAM_RECORD_SIZE` when calling `ham_env_create_db`. Small records
are packed into the Btree leafs and do not require allocation of
external blob space, further increasing performance.

### Pagesize

The default pagesize is always a good start. However, if your keys are
larger, you might want to increase the page size. Otherwise pages have
to be split too often. Again it helps if you write a benchmark or use
`ham_bench`.

### Compiler Flags

The GNU compiler collection has a few switches which squeeze out extra
performance:

~~mfpmath=sse~~Ofast ~~flto~~march=native -funroll-loops

This switch can be enabled at compile time:

./configure CFLAGS=“~~mfpmath=sse~~Ofast ~~flto~~march=native
-funroll-loops”

### Transactions (version 2.x)

In 2.x, transaction states are stored in memory and are consolidated
with the B+tree index at runtime. \
This consolidation is tricky when duplicate keys are involved, therefore
performance will be a bit better if duplicate keys are avoided. Also,
when inserting values it is VERY important to use the HAM*OVERWRITE\
flag whenever possible. An insert with HAM*OVERWRITE will not require
any disk I/O.

Also, you can store the Transaction log and journal on a separate disk
to avoid disk seeks. Use \`HAM*PARAM*LOG\_DIRECTORY\` when creating or
opening an Environment.

### How can I tune hamsterdb for stability?

\* HAM*ENABLE*RECOVERY Writes all modified pages to a write-ahead log
file. If the application crashes, hamsterdb will read these log files
and recover itself.\
 \* HAM*ENABLE*FSYNC Calls fsync () and flushes modified buffers to the
harddisk. This protects against system crashes (i.e. power failures),
but costs lots of performance.

### Is hamsterdb thread-safe? Does it support concurrency?

Since version 2.0.2 hamsterdb is thread safe.

Prior to 2.0.2, the hamsterdb library was thread safe, but the handles
(ham*db*t, ham*env*t etc.) are not. If you want to access a handle from
several threads, you have to synchronize access with a mutex or a
critical section. hamsterdb does not support concurrent Database access.
