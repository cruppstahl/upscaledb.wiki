See [[RoadmapDone]] for the things that were already implemented.

### heavy-weight Compression ###
Different libraries should be supported:
   * ~~snappy~~
   * ~~lzf~~
   * ~~lzo~~
   * ~~zlib~~

Compression should be available...
   * ~~for the journal~~
   * ~~for the records~~
   * ~~for the keys~~

### ~~hola - hamsterdb online analytical functions~~
   * An API for performing COUNT ... [where], COUNT DISTINCT ... [where], SELECT, SUM, AVERAGE
   * implemented in 2.1.8

### ~~ Improve performance for remote access~~
   * need to get rid of ProtocolBuffers - too slow

### Python API

### Delta updates
   -> described in the TODO file

### Bulk updates

### lightweight compression for the keys
   * ~~using any of the above algorithms (snappy, zlib, lzo, lzf)~~
   * prefix compression (requires delta updates, bulk updates)
   * bitmap compression for integers

### Hot backups
  -> described in the TODO file

### Database Concurrency
Requirement: a single database access should be wait-free and non-blocking. 

This requirement is covered in a separate design document: [[Concurrency design]].

### Preallocate file space
When creating a file, add a new PARAM option which allows to preallocate index storage for N keys. These pages should be aligned in a way that is optimized for CPU caches. The key word is "cache oblivious btree", and there are many research papers:
http://www.cc.gatech.edu/~bader/COURSES/UNM/ece637-Fall2003/papers/BDF00.pdf, http://www.cs.cmu.edu/~jfineman/cobtree.pdf, http://arxiv.org/pdf/1307.5899.pdf.

At creation, the index is pre-allocated and the space required by the index is reserved for index page allocations (and nothing else!). Also, the whole file can be mmapped, instead of using read(2). A distribution function then returns the offset of a page in this reserved space.

### MySQL support
Create a MySQL backend for hamsterdb.

### Scans

Scans are read-only operations applying predicates. The trick is that multiple threads can run scans, but in the database engine everything is traversed only once, and the key/value pairs are sent to the scan handlers in parallel. Remote predicate functions can be written in Lua. There's a design document with more information.

If the client sends a new scan then a thread (one per CPU) starts scanning the table. When the next scan arrives then this CPU picks up the new scan by delaying the previous one, and then handling both together.
If the new scan is "too far away" from the others then a new thread starts scanning from the beginning. Each scan could have a "priority" setting which decides who has to wait and who can run.

http://vldb.org/pvldb/vol5/p526_georgiosgiannikis_vldb2012.pdf
