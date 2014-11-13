Closing a Database
==================

Database handles are closed with `ham_close`. This function implicitly
flushes the Database, writes the modified file to disk and closes the
file handle. If you forget to call this function you will lose your data
and the Database may be corrupted!

Prior to closing a Database, all Transactions and Cursors of this
Database must be closed. Transactions can be aborted (or committed)
automatically if the flag `HAM_TXN_AUTO_ABORT` (or `HAM_TXN_AUTO_COMMIT`
respectively) were specified.

Cursors are closed automatically if the flag `HAM_AUTO_CLEANUP` was
specified. Otherwise you have to call `ham_cursor_close` on each opened
Cursor to avoid memory leaks.

    ham_status_t
    ham_db_close (ham_db_t *db, ham_u32_t flags);

[API reference of
ham_db_close](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#gac0e1e492c2b36e2ae0e87d0c0ff6e04e)

The following snippet closes the Database, and automatically closes all
open Cursors.

    if ((st = ham_db_close (db, HAM_AUTO_CLEANUP))) {
      printf ("ham_close failed: %d \n", st, ham_strerror (st));
      exit (–1);
    }

