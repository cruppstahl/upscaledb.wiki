This is not yet a design, rather a sketch book for ideas.

### Objectives
1. ~~~Freelist becomes obsolete (it costs lots of performance)~~~ - done
1. Delta updates
1. Remove structural dependencies (i.e. linked lists between databases, transactions, cursors, pages...)
1. A single append-only file
1. Compression
1. Encryption

### Implementation
Each API function locks at least one object:
    - Environment (usually a shared lock, but ham_env_close locks exclusively)
    - Database (usually a shared lock, but ham_db_close locks exclusively)
    - Others (Cursor, Transaction) - always exclusive locks
Internally, all shared state has to be eliminated or transformed into read-only state (With atomic updates). This includes
    - Cache/Page list in the Page Manager
    - Freelist (has to be removed)
    - List of open Databases
    - List of open Transactions (and their data)
    - List of open Cursors (and their data)

All objects have to be reviewed, i.e. db->set_error()/db->get_error() have to be removed. The Transactions and the delta updates have to be separated from each other. There will be many more changes required...

The file is a container for streams:
1. meta information (the header page)
1. pages (delta updates)
1. log (should sooner or later become obsolete through atomic accesses)
1. journal

### Roadmap

1. ~~~Blob pages store their own freelist information and know when they are empty~~~
1. ~~~PageManager handles free pages; get rid of the freelist~~~
1. Btree: separate SMOs from the actual operations
1. Btree: run the SMOs in background
1. "vacuumize", reuse unused pages (or always append, depending on
    configuration)
1. transform btree to a "true" ARS without the WAL
    * SMOs must be atomic
    * split is performed offline, then atomically updated in the page mapping
    * same for merges (get rid of shifts)
    * Cursors must continue to work if their page is replaced or SMO'ed
1. Rewrite TTree operations as delta updates; a delta update thus becomes part of a Transaction
1. merge delta updates
1. merge delta updates in background
1. merge committed transactions in background

### Ideas

1. hot backups (COMM)
1. journal could be compressed (COMM)
1. journal could be AES-encrypted (COMM)

### Questions

1. can we still shrink the file when closing it? - no, unless we try to
    vacuumize before closing
1. SMOs must be atomic and must not conflict when multiple SMOs appear
    at the same time
1. how to have a commercial and non-commercial version with and without
    concurrency, by using the same code base?
1. When a file is opened/recovered, how to proceed? The start of a stream (= last checkpoint) is read from the file tail, but how to know where the delta updates continue, without searching through the whole file? Especially since the delta updates might be scattered all over the place?
1. Log/Journal/Delta updates will create lots of garbage in the file; how can we re-use the deleted space?

I/O operations should be parallel; especially SSDs can support up to 64 parallel IOps (see http://highscalability.com/blog/2012/12/10/switch-your-databases-to-flash-storage-now-or-youre-doing-it.html). Queue dirty pages in the background and write them asynchronously. Also read pages asynchronously by trying to "look ahead". Records can be fetched asynchronously (maybe this requires new APIs).

More information: http://queue.acm.org/detail.cfm?id=2513575

