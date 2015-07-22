### PRO: zint32 compression
   * in process, nearly done

### Rebranding

### Win32 I/O is slow - why?
might be related to the background thread. investigate!

### Delta updates
Described in the TODO file

### Prefix compression
also release as a standalone library, just like libfor

### Compressed record IDs
described in TODO file

### Record compression
also release as a standalone library, just like libfor

### Support pages with different sizes
it might be enough if each database can have a different index size and a different blob size; also, the header page should be fixed length

### Database Concurrency
This requirement is covered in a separate design document: [[Concurrency design]].
Also see: PALM VLDB '11: Latch-free B+Tree on Many-Cores

### create a MySQL backend

### PRO: improve performance of SIMD lookups
   * look into SIMD Galloping Search (Lemire et al)
   * B. Schlegel, R. Gemulla, and W. Lehner. k-ary search on modern
       processors. In DaMoN, pages 52–60, 2009.
   * J. Zhou and K. A. Ross. Implementing database operations using simd
       instructions. In SIGMOD Conference, pages 145–156, 2002.
   * T. Willhalm, N. Popovici, Y. Boshmaf, H. Plattner, et al. Simd-scan:
       Ultra fast in-memory scan using vector processing units. PVLDB,
       2(1):385–394, 2009.  





### Scans

Scans are read-only operations applying predicates. The trick is that multiple threads can run scans, but in the database engine everything is traversed only once, and the key/value pairs are sent to the scan handlers in parallel. Remote predicate functions can be written in Lua. There's a design document with more information.

If the client sends a new scan then a thread (one per CPU) starts scanning the table. When the next scan arrives then this CPU picks up the new scan by delaying the previous one, and then handling both together.
If the new scan is "too far away" from the others then a new thread starts scanning from the beginning. Each scan could have a "priority" setting which decides who has to wait and who can run.

http://vldb.org/pvldb/vol5/p526_georgiosgiannikis_vldb2012.pdf
