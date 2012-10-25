## Performance
Transaction tree (in-memory operations): avoid malloc/free, use page allocators

## API cleanups
  * rename ham_env_open_ex to ham_env_open, remove ham_open[_ex]
  * rename ham_env_create_ex to ham_env_create, remove ham_create[_ex]
  * rename ham_cursor_find_ex to ham_cursor_find
  * clean up ham_get_parameters, ham_env_get_parameters, ham_get_flags
  * clean up ham/hamsterdb_stats.h, ham/hamsterdb_int.h
  * replace all hints and DAMs with two exclusive flags (non-persistent, per Environment):
    * optimize size
    * optimize speed
  * and others...

## Transactions
  * Allow usage without Journal
  * Allow usage without Recovery
  * Allow in-memory

## Freelist

The new freelist stores only empty pages, and it's a linked list. This linked list is also stored
in an in-memory structure; the pages are sorted by page ID. If a new page is allocated then the freelist tries to retrieve a page that is closely AFTER the current page.
If the freelist is empty then it allocates new pages; in this case always allocate more than one page (unless the Environment is optimized for size).

Every blob page header has information about the free space:
  * total number of free bytes
  * size of largest block
  * size of smallest block

At start time, this information is cached whenever it is found in one of the headers (i.e. when a blob-page is loaded). 

This information is persisted in the header page (although this information is non-authoritative because it might be out of date).

If a page potentially matches a free block, then the page is searched for the free block. The information about the free blocks is cached in RAM.

Another advantage of this approach is that the 32bit block size is no longer required. This forces records to be aligned to 32bit boundaries, which can cause a big overhead for small records. (Indeed bdb files are a bit smaller than hamsterdb files).

The freelist ownership can then be moved from the Environment to the Database.

@@@ need a migration path for updating the files!

## Database Concurrency

Remove the global page list and move it from the Environment into the Database. The only shared resource is the cache, the configuration (in the header page), the memory allocator and the device.

Also, improve the cache; by default do not reduce it to 2 MB but allocate as much cache as required to keep the whole index in RAM. If there are pure index operations then there should be zero I/O required!

## Btree

@@@ this needs more thinking; i need an incremental approach!

  * Use big pages (128kb or 256kb)
  * The node is split into "buckets" of 1 or 2 kb size (need to run some tests for the best size)
  * The node contains a header, the bucket headers and the buckets
  * The node header contains a magic, a version, the number of buckets and the offset of the bucket headers
  * A bucket header contains of the number of elements, the number of free bytes, 8 bytes for flags
  * A bucket is just a list of key/value flags

The buckets can contain several things:
  * Key/value pairs
  * An overflow area for an extended key
  * An overflow area for a duplicate key
  * An optional bloom filter
  * The skip-list separates the page into buckets, and these buckets can be used for arbitrary stuff:
    * store index keys
    * store record IDs (separate them from the index keys)
    * lazy sorting (insert unsorted, sort on demand)
    * optional bloom filter
    * duplicate keys are stored in the tree, not in an overflow area
    * different compression algorithms in the index (i.e. prefix compression)
    * embed extended keys in the index, not in an overflow area (if possible)

  * relax btree rules, i.e. avoid frequent merges/splits
