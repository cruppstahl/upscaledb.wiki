### ~~Record Numbers~~
Whenever the recno is incremented it's currently stored in the header page, which requires flushing the header page in every Transaction. Better do not store the updated recno at all, but but simply read it from the index with a cursor when the database is opened. (use HAM_CURSOR_MOVE_LAST). This will improve performance, especially when recovery is enabled.

### ~~API cleanups~~
  * rename ham_env_open_ex to ham_env_open, remove ham_open[_ex]
  * rename ham_env_create_ex to ham_env_create, remove ham_create[_ex]
  * rename ham_cursor_find_ex to ham_cursor_find
  * clean up ham_get_parameters, ham_env_get_parameters, ham_get_flags
  * clean up ham/hamsterdb_stats.h, ham/hamsterdb_int.h
  * and many others...

These changes also affect the public interfaces of C#, C++ and the Java API!
Also, this requires an overhaul of the documentation.

### ~~Improve fsync performance~~
There's no need to fsync in Journal::abort().

### ~~Rewrite mmap handling~~
Currently mmap support is poorly implemented. When opening the database, have a single map on the WHOLE file. The cache then must not free those pages. When creating the file (or when appending pages) mmap will never be called.

~~If the Environment is opened read-only then we can make the mmapped pages read only as well. (already done)~~

On win32 we can fallback to the default pagesize of 16kb. No need to continue with 64kb. This requires a few changes in the unittests but simplifies things on all levels.

Also requires to change the logic regarding cache purging.

Make sure that the documentation and the FAQ are updated.

### ~~Transactions~~
  * Allow with in-memory Environments

## 2.1.1

### ~~Rewrite the Freelist~~ (cancelled, no performance gain)
The new freelist stores only empty pages, and it's a linked list. This linked list is also cached
in memory; the cache is initialized when opening the Environment. The pages are sorted by page ID. If a new page is allocated then the freelist tries to retrieve a page that is closely AFTER the current page.
If the freelist is empty then it allocates new pages; in this case always allocate more than one page (unless the Environment is optimized for size).

Every blob page header has persistent information about the free space:
  * total number of used bytes
In addition it stores the non-persistent information about the currently known free blobs. This information is not re-created when the database is reopened (we *could* store it in the header page though). Also, we can remove some elements from the blob header structure, making it smaller (i.e. compressed size/original size etc).

If a page is empty (number of free bytes == usable pagesize) the page is moved to the freelist.

Another advantage of this approach is that the 32byte block size is no longer required. This forces records to be aligned to 32byte boundaries, which can cause a big overhead for small records. (Indeed bdb files are a bit smaller than hamsterdb files).

The freelist ownership can then be moved from the Environment to the Database (now or later).

Try to optimize everything to get atomic operations and to avoid logging. Also, adjust Changeset::flush if necessary.

This will also require a migration path. And since we have to change the fileformat, we also can prepare everything for the "Preallocated file space" and for the "Btree rewrite". The migration path requires an export-tool and an import-tool. The export tool is linked statically.

### ~~Improve performance of cache flushes~~ (cancelled, no performance gain)
When purging Caches: first collect all page candidates in a separate list (up to 20), and remove them from the cache. Then sort this list by page-id, then flush the pages with writev.

### ~~Improve Monitoring~~
Track usage statistics, mainly for regression tests and performance analysis.

### ~~Refactor unittests~~
Get rid of the inhouse unittest framework; use Catch

## 2.1.2

### ~~Improve client/server performance~~
The client/server performance is currently 10 times slower than local access. Investigate why, and try to come up with a fix (without rewriting the whole thing).

### ~~AES encryption~~
Fix the problems of the previous implementation: 
  * also include log files
  * also include journal files
  * also include header file
The password is specified when opening/creating the environment (HAM_PARAM_ENCRYPTION_PASSWORD). 

Use the AES implementation from OpenSSL because it includes hardware acceleration.

For now this is only for C/C++, not for Java/.NET.

### ~~Reduce file size~~
If a lot of pages are moved to the freelist then the file size can be reduced.

***

### Preallocate file space
When creating a file, add a new PARAM option which allows to preallocate index storage for N keys. These pages should be aligned in a way that is optimized for CPU caches. The key word is "cache oblivious btree", and there are many research papers:
http://www.cc.gatech.edu/~bader/COURSES/UNM/ece637-Fall2003/papers/BDF00.pdf, http://www.cs.cmu.edu/~jfineman/cobtree.pdf, http://arxiv.org/pdf/1307.5899.pdf.

At creation, the index is pre-allocated and the space required by the index is reserved for index page allocations (and nothing else!). Also, the whole file can be mmapped, instead of using read(2). A distribution function then returns the offset of a page in this reserved space.

### Btree rewrite
Rewrite the Btree; the ultimate goal is to reduce I/O and improve performance. I/O is reduced by giving users fine-grained control to describe the data, and hamsterdb will select a Btree node format which suits this data. In addition, the BtreeNode will be parameterized through templates, giving an additional performance boost. Also, the changes should concentrate on reducing the I/O when recovery is enabled; i.e. if key and record are < 20 bytes then both could be stored in the leaf. Subsequent updates to the same leaf can then be combined into a single atomic flush to disk.

Another goal is to improve concurrency. For now there's no concurrency, but sooner or later there will be. The node layout should offer ways to efficiently implement concurrency, i.e. by allowing lookups and inserts at the same time. One idea is to lazy-insert (see below) keys, if the node still has capacity. This lazy insertion is at the end of the btree node, and lookup operations can be performed at the same time (the lazy insert operation will increment the atomic node->count variable when it is done). A lock is only required if the page is split, or if the lazily inserted data is re-inserted in the tree. (There is however only one insert at a time, otherwise there can be race conditions.)

Each Btree node can be configured to contain the following data:
  * constant size keys (do not store "size" with each key, uses binary search)
  * variable size keys (stores "size" with each key, uses linear search with help of skip list)
  * record IDs (are stored separately from the keys)
  * inline records (can be stored in BTree leaf if page size is large enough)
  * extended keys are no longer required because variable size keys are stored in the page node
  * rewrite duplicate keys - WITHOUT a duplicate table!
  * "lazy inserts": keys are appended to the page and only inserted when a lookup is made

When the Database is created, the user can specify the data type, the record type, the key size, the record size, whether keys or records have fixed sizes etc. This includes data types like UINT8, INT8, UINT16, INT16 etc. For each of these hamsterdb will provide a comparison function and create a BtreeNode based on template parameters with Policies. 

Additional issues:
  * The node header contains a magic, a version, an optional checksum and a description of the node format

Extended keys
  * disallow extended keys if they're > 10% of the pagesize; do NOT move them into an external bucket or blob
  * just store the key in the node
  * if a node contains extended keys: fall back to linear search (with help of a skip list)
  *  remove the prefix key compares, and the compare function no longer needs to check against errors

Duplicate keys
  * the duplicates are stored as flags, key, counter followed by a number of record IDs
  * what if the node overflows? move to a new node, allocate a new key (with an incremented counter)??
    -> how are others solving that problem? do they return an error?
  * use a variable-length encoding for the counter
  * if a node contains duplicates: fall back to linear search (with help of a skip list)

Compression
  * default: each key size is the same
  * if key size is dynamic (either if extended keys or duplicates are used, or if a flag is set):
    try to compress the data in a bitstream as good as possible
  * then: support prefix compression
  * support other compression types

Things to look into:
  * need an incremented approach
  * need an upgrade path (already solved via ham_export/ham_import)
  * relax btree rules, i.e. avoid frequent merges/splits
  * support TTL/time series???

Roadmap:
  * rewrite the existing functionality with a template class
  * add support for fixed length keys (INT8, UINT8, INT16, UINT16, INT32, UINT32, FLOAT, DOUBLE, STRING[], BLOB[])
  * add support for variable length keys (STRING, BLOB) with linear search, skip list
  * remove extended key handling
  * rewrite duplicate key support
  * add support for fixed length records that can be embedded in the node
  * add row level compression

### MySQL support
Create a MySQL backend for hamsterdb.

### Database Concurrency
Requirement: a single database access should be wait-free and non-blocking. 

First identify all modules and decide whether they must be wait-free, concurrent or not. I.e. mem must be concurrent, device must be concurrent, btree-find must be wait-free, etc. Maybe even split btree-insert into a btree-reorg (for SMOs, merging, splitting - not wait-free) and a wait-free part.
Then force a clear separation in the implementation of those modules. Avoid calls from wait-free to non-wait-free modules. Keep statistics of the waits (if there are any) for the regression tests and for performance analysis. Try to find analysis tools which can enforce this behaviour.

My first idea was that it will be required to modify or split some modules which are currently per-Environment, and that need to be broken down per database. I.e. the global page list could be split into per-database lists, the freelist should be split etc. But if access to a single database also should be concurrent then there won't be an advantage for doing that. These modules can stay as they are, but should collect statistics about the locks that they keep, and based on those statistics they can be rewritten.

Also, improve the cache; by default do not reduce it to 2 MB but allocate as much cache as required to keep the whole index in RAM. If there are pure index operations then there should be zero I/O required!

The various linked lists that currently exist will become lock-free containers. Look into TBB for such structures and algorithms.

Each operation first locks the Environment, usually for reading (only few operations require a write lock, i.e. closing the Environment). Each database also has such a lock. Regular operations (insert, find, erase) only require the shared lock. Closing or erasing that database requires an exclusive lock.

Transaction *objects* are single threaded and therefore always lock exclusively. But access to the transaction *tree* might be shared. For a start, the whole transaction tree can be viewed as a single module with serialized access. Only if this turns out to be a bottleneck then we have to think about solutions. However, the Transaction module must become wait-free for this, and the btree access has to be split and removed from the Transaction routines.

I/O operations should be parallel; especially SSDs can support up to 64 parallel IOps (see http://highscalability.com/blog/2012/12/10/switch-your-databases-to-flash-storage-now-or-youre-doing-it.html). Queue dirty pages in the background and write them asynchronously. Also read pages asynchronously by trying to "look ahead". Records can be fetched asynchronously (maybe this requires new APIs).

More information: http://queue.acm.org/detail.cfm?id=2513575

### Scans

Scans are read-only operations applying predicates. The trick is that multiple threads can run scans, but in the database engine everything is traversed only once, and the key/value pairs are sent to the scan handlers in parallel. Remote predicate functions can be written in Lua. There's a design document with more information.

If the client sends a new scan then a thread (one per CPU) starts scanning the table. When the next scan arrives then this CPU picks up the new scan by delaying the previous one, and then handling both together.
If the new scan is "too far away" from the others then a new thread starts scanning from the beginning. Each scan could have a "priority" setting which decides who has to wait and who can run.

http://vldb.org/pvldb/vol5/p526_georgiosgiannikis_vldb2012.pdf
