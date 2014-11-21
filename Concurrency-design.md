This is not yet a design, rather a sketch book for ideas.

## VISION
  - multiple readers, multiple writers
  - writers are using delta updates whenever possible
  - major operations are performed in background
  - do not block anything while I/O is performed!
  - try to be non-atomic as much as possible
  - avoid mutable state as much as possible

- preparations
    - need very fast (exclusive) latches
        http://preshing.com/20120226/roll-your-own-lightweight-mutex/
        boost/smart_ptr/detail/spinlock*
    - need atomic functions/macros/variables

- move "purge cache" into background
    1) page list is not modified while it is traversed/modified
        - the purger will traverse the list only from back to front
        - the list's operation are only atomic regarding back to front
            traversals, not reverse
        - the purger must not modify the list; it will only unmap/free the
            page buffer!
    2) it must be an atomic operation to lock the page as "in use" and to
        check this lock!
    3) PageManager: when fetching a page that is currently flushed to disk:
        wait till flush is finished, then return the page

- reduce the functions which modify the pages; all other functions just get
    a const page

- support multiple worker threads which perform I/O

- one lock per database
    1) use shared lock on Environment (really required? can we avoid this?)
    2) use exclusive lock on Database
        - how to return temporary data to the user and avoid race conditions?
        - which modules are shared between threads?
            1base/error
            1errorinducer
            1mem
            2config
            2device
            3blob_manager
            3cache
            3changeset
            3journal
            3page_manager
            4env
    3) use thread-exclusive locks on Cursor, Transaction
    4) requires multiple change sets: one per operation/transaction
    5) try to NOT share blob pages between databases?
    6) split the whole code base into "modules", define their behaviour
        regarding locking; implement and document
    7) what about db->set_error?

- erase db: mark db as deleted, delete pages/blobs in background
    - is the page-per-database-list still required?

- flush committed transactions in background

- prefetch index in background

- merge pages in background

- split pages non-blocking, i.e. have multiple versions of a page, then
    perform an atomic split by swapping pointers

- introduce delta updates
    - they get merged by the purger thread whenever the page is flushed,
        or sync. whenever space is needed or a split is required
    - committed transactions are transformed to delta updates


1. Remove structural dependencies (i.e. linked lists between databases, transactions, cursors, pages...)
1. Refactor and make atomic:
    1. PageManager
    1. HeaderPage of the Environment
    1. Database list
    1. Transaction list
    1. Cursor list
    1. etc...
1. Flush purged pages in background
1. Flush committed Transactions in background
1. Apply SMOs in background ("janitor")
1. Apply delta updates in background ("janitor")

### Notes
Environment and Database objects are non-blocking. Cursors and Transactions lock exclusively as soon as they are used.

Internally, all shared state has to be eliminated or transformed into read-only state (With atomic updates). This includes
   * Cache/Page list in the Page Manager
   * ~~Freelist (has to be removed)~~
   * PageManager
   * Environment header
   * List of open Databases
   * List of open Transactions (and their data)
   * List of open Cursors (and their data)

All objects have to be reviewed, i.e. db->set_error()/db->get_error() have to be removed. The Transactions and the delta updates have to be separated from each other. There will be many more changes required...


I/O operations should be parallel; especially SSDs can support up to 64 parallel IOps (see http://highscalability.com/blog/2012/12/10/switch-your-databases-to-flash-storage-now-or-youre-doing-it.html). Queue dirty pages in the background and write them asynchronously. Also read pages asynchronously by trying to "look ahead". Records can be fetched asynchronously (maybe this requires new APIs).

More information: http://queue.acm.org/detail.cfm?id=2513575

