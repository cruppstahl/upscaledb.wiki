## Performance
Transaction tree (in-memory operations): avoid malloc/free, use page allocators

## API cleanups
  * rename ham_env_open_ex to ham_env_open, remove ham_open[_ex]
  * rename ham_env_create_ex to ham_env_create, remove ham_create[_ex]
  * rename ham_cursor_find_ex to ham_cursor_find
  * clean up ham_get_parameters, ham_env_get_parameters, ham_get_flags
  * clean up ham/hamsterdb_stats.h, ham/hamsterdb_int.h
  * and others...

## Transactions

  * Allow usage without Journal
  * Allow usage without Recovery
  * Allow in-memory

## Freelist

The new freelist stores only empty pages, and it's a linked list.

Every page header has information about the free space:
  * total number of free bytes
  * size of largest block
  * size of smallest block

At starttime, this information is cached whenever it is found in one of the headers (i.e. when a blob-page is loaded).

If a page potentially matches a free block, then the page is searched for the free block. The information about the free blocks is cached in RAM.

Another advantage of this approach is that the 32bit block size is no longer required. This forces records to be aligned to 32bit boundaries, which can cause a big overhead for small records. (Indeed bdb files are a bit smaller than hamsterdb files).

The freelist ownership can then be moved from the Environment to the Database.

When a new page is allocated then it can be taken from the freelist. If not then the freelist will allocate
a few new pages and return one of them.

@@@ need a migration path for updating the files!

## Database Concurrency

Remove the global page list and move it from the Environment into the Database. The only shared resource is the cache, the configuration (in the header page), the memory allocator and the device.

Also, improve the cache; by default do not reduce it to 2 MB but allocate as much cache as required to keep the whole index in RAM. If there are pure index operations then there should be zero I/O required!

## Btree

@@@ this needs more thinking; i need an incremental approach!

  * Use big pages (128kb or 256kb)
  * Use a skip-list index up front
  * The skip-list separates the page into buckets, and these buckets can be used for arbitrary stuff:
    * store index keys
    * store record IDs (separate them from the index keys)
    * lazy sorting (insert unsorted, sort on demand)
    * optional bloom filter
    * duplicate keys are stored in the tree, not in an overflow area
    * different compression algorithms in the index (i.e. prefix compression)
    * embed extended keys in the index, not in an overflow area (if possible)

  * relax btree rules, i.e. avoid frequent merges/splits
