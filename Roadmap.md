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

### Provide debian/ubuntu packaging

### Improve Caching performance
This needs a good benchmark - insert random keys up to 20 GB.

### Improve performance of cache flushes
When purging Caches: first collect all page candidates in a separate list (up to 20), and remove them from the cache. Then sort this list by page-id, then flush the pages.

### Give cache priority to index pages
Introduce a new cache size "CACHE_INCREASE_DYNAMICALLY". This keeps all index pages in RAM, and some of the blob pages too.

### AES encryption
Fix the problems of the previous implementation: 
  * also include log files
  * also include journal files
  * also include header file
The database header of an encrypted file requires a new magic (i.e. HEN), and the password is specified when opening/creating the environment (HAM_PARAM_ENCRYPTION_PASSWORD). 

Each 16 byte block is encrypted with KEY ^ offset; if direct I/O is required then the data has to be aligned to 16 byte-offsets. The database header (the first 16 bytes including the magic) are not encrypted.

Use the AES implementation from OpenSSL because it includes hardware acceleration.

Only for C/C++, not for Java/.NET.

### Rewrite the Freelist
The new freelist stores only empty pages, and it's a linked list. This linked list is also cached
in memory; the cache is initialized when opening the Environment. The pages are sorted by page ID. If a new page is allocated then the freelist tries to retrieve a page that is closely AFTER the current page.
If the freelist is empty then it allocates new pages; in this case always allocate more than one page (unless the Environment is optimized for size).

Every blob page header has persistent information about the free space:
  * total number of free bytes
  * size of largest block
  * size of smallest block
In addition it stores the non-persistent information about the currently known free blobs. This information is not re-created when the database is reopened (we *could* store it in the header page though). Also, we can remove some elements from the blob header structure, making it smaller (i.e. compressed size/original size etc).

If a page is empty (number of free bytes == usable pagesize) the page is moved to the freelist.

Another advantage of this approach is that the 32byte block size is no longer required. This forces records to be aligned to 32byte boundaries, which can cause a big overhead for small records. (Indeed bdb files are a bit smaller than hamsterdb files).

The freelist ownership can then be moved from the Environment to the Database.

Try to optimize everything to get atomic operations and to avoid logging. Also, adjust Changeset::flush if necessary.

A freelist page can be reserved for the index of a specific database. This is required for preallocation of file space.

This will also require a migration path. And since we have to change the fileformat, we also can prepare everything for the "Preallocated file space" and for the "Btree rewrite". The migration path requires an export-tool and an import-tool; both are statically linked.

Also, the header page has now room for more metadata. The current default is 16 databases. Now there should be room for a few thousands. This makes the HAM_PARAM_MAX_DATABASES obsolete.

### Preallocate file space
When creating a file, add a new PARAM option which allows to preallocate index storage for N keys. These pages should be aligned in a way that is optimized for VM (unless this adds lots of complexity). The whole index should be prepared on disk:
  # file is truncated to the new size
  # file is mmapped
  # all reserved index pages are moved to the freelist and reserved for this specific database index 

***

### Refresh the existing Python API
It's terribly outdated. Make sure that it works, add it to the main source repository and to the release process.

### Transactions
Redesign the Transaction implementation and reimplement with std::map; see TODO file for more information.

The primary motivations for this are:
   * reduce the code base; remove rb.h and others
   * simplify the code
   * streamline memory allocations and use a custom allocator

### Btree rewrite
Rewrite the Btree; the ultimate goal is to reduce I/O and improve performance. I/O is reduced by giving users fine-grained control to describe the data, and hamsterdb will select a Btree node format which suits this data. In addition, the BtreeNode will be parameterized through templates, giving an additional performance boost. Also, the changes should concentrate on reducing the I/O when recovery is enabled; i.e. if key and record are < 20 bytes then both could be stored in the leaf. Subsequent updates to the same leaf can then be combined into a single atomic flush to disk.

Each Btree node can be split into multiple buckets. A bucket can contain the following data:
  * constant size keys (do not store "size" with each key, uses binary search)
  * variable size keys (stores "size" with each key, uses linear search)
  * record IDs (are stored separately from the keys)
  * inline records (can be stored in BTree leaf if page size is large enough)
  * overflow for extended keys
  * overflow for duplicate keys
  * "lazy inserts" (unsorted keys)

When the Database is created, the user can specify the data type, the record type, the key size, the record size, whether keys or records have fixed sizes etc. This includes data types like UINT8, INT8, UINT16, INT16 etc. For each of these hamsterdb will provide a comparison function and create a BtreeNode based on template parameters with Policies. 

SSD support

  * SSDs have different sector sizes for reading and writing. If a page has "write-size" (around 1 MB), and each bucket fits into a "read size" then each bucket could be read separately.

Additional issues:

  * Use big pages (128kb or 256kb)
  * --> really? then harddisk writes are not atomic. A high fanout in the btree would allow better concurrency. do some benchmarks against 4kb pages
  * The node is split into "buckets" of 1 or 2 kb size (need to run some tests for the best size)
  * The node contains a header, the bucket headers and the buckets
  * The node header contains a magic, a version, the number of buckets and the offset of the bucket headers
  * A bucket header contains of the number of elements, the number of free bytes, 8 bytes for flags
  * A bucket is just a list of key/value flags

Extended keys
  * if the key does not fit into the current bucket: move key into the next bucket
  * if a bucket contains extended keys: fall back to linear search
  * then remove the prefix key compares, and the compare function no longer needs to check against errors
  * disallow extended keys if they're > 10% of the pagesize; do NOT move them into an external bucket or blob

Duplicate keys
  * the duplicates are stored as flags, key and then a number of record IDs
  * if necessary, allocate more adjacent blogs
  * if a bucket contains duplicates: fall back to linear search

Compression
  * default: each key size is the same
  * if key size is dynamic (either if extended keys or duplicates are used, or if a flag is set):
    try to compress the data in a bitstream as good as possible
  * then: support prefix compression
  * support other compression types

Things to look into:
  * need an incremented approach
  * need an upgrade path (solved via ham_export/ham_import)
  * relax btree rules, i.e. avoid frequent merges/splits
  * support TTL

### Improve leaf pages caching
Store start/end key of each leaf page in a separate lookup table in order to avoid btree traversals. This could be part of the hinter.

  * one such cache per database
  * should work for insert/find/erase

### MySQL support
Create a MySQL backend for hamsterdb.

### Database Concurrency
Remove the global page list and move it from the Environment into the Database. The only shared resource is the cache, the configuration (in the header page), the memory allocator and the device.

Also, improve the cache; by default do not reduce it to 2 MB but allocate as much cache as required to keep the whole index in RAM. If there are pure index operations then there should be zero I/O required!

The locking is basically a multiple readers/one writer lock per database. However, long scans should lock the Btree while inserts only write-lock the Transaction tree (and read-lock the Btree when checking for an
existing key).

Each Database now has its own lock; this includes the Transaction tree. It's a shared read/write lock. I/O operations should be parallelized; especially SSDs can support up to 64 parallel IOps (see http://highscalability.com/blog/2012/12/10/switch-your-databases-to-flash-storage-now-or-youre-doing-it.html). Queue dirty pages in the background and write them asynchronously. Also read pages asynchronously by trying to "look ahead" (unless they're already mapped into memory).