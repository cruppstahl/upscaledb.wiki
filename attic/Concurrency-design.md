This is not yet a design, rather a sketch book for ideas.

### Objectives
The concurrency vision for hamsterdb works as follows:

1. There are multiple readers and multiple writers
1. writers only modify the cached pages
    1. preferably by attaching delta updates
    1. ... or attaching a TransactionOperation
1. periodically, the modified pages are flushed to disk -> in background!
1. if transactions are enabled then the changeset is flushed to disk -> in background!
1. Delta Updates are merged in background, preferably in parallel (blocking reads, but allowing
    for more DUs to be attached)

### Implementation
1. ~~Freelist becomes obsolete (it costs lots of performance)~~ - done
1. remove TransactionOperations from the txn-code; rename to DeltaUpdate
1. Delta Updates are managed internally in the node, applied asynchronously
1. A TransactionOperation can become a DeltaUpdate without requiring blocking allocations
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
Each API function locks at least one object:
   * Environment (usually a shared lock, but ham_env_close locks exclusively)
   * Database (usually a shared lock, but ham_db_close locks exclusively)
   * Others (Cursor, Transaction) - always exclusive locks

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

