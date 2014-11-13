Working with Transactions
=========================

A Transaction is an atomic, consistent, isolated and durable (“ACID”)
unit of work. Transactions guarantee that all database operations of
this Transactions are either all written to the database in one atomic
“commit” or cancelled and undone in one atomic “abort”. To read more
about Transactions, Wikipedia provides a good entry point:
[http://en.wikipedia.org/wiki/Database\_transactions](http://en.wikipedia.org/wiki/Database_transactions).
The following chapter describes the state of Transaction support in
hamsterdb, and gives a primer how to use them.

hamsterdb 2.x allows an unlimited number of Transactions to be created
in parallel. The Transactions do not block each other in a traditional
sense (i.e. they do not block access to the database pages). However, if
a Transaction tries to read or modify a key that is currently modified
in another active Transaction then the error `HAM_TXN_CONFLICT` is
returned. hamsterdb 2.x implements the “read-committed” isolation level.

Enabling Transactions
---------------------

Transaction support has to be explicitly enabled with the flag
`HAM_ENABLE_TRANSACTIONS` when creating or opening an Environment or a
Database. The support for Transactions comes with a certain cost
regarding performance, because it implicitly enables logging/recovery.
The following code enables the use of Transactions:

    st = ham_env_create (&env, “test.db”, HAM_ENABLE_TRANSACTIONS, 0644, 0);
    if (st != HAM_SUCCESS) {
      printf ("error %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }

Beginning a new Transaction
---------------------------

A new Transaction can be started with `ham_txn_begin`. The parameter
`reserved` is unused and should be set to NULL. The flags are also
unused and should be set to 0. The `name` is optional and can later be
retrieved with `ham_txn_get_name`.

    ham_status_t
    ham_txn_begin (ham_txn_t **txn, ham_env_t *env, const char *name,
                void *reserved, ham_u32_t flags);

[API reference for
ham_txn_begin](http://hamsterdb.com/public/scripts/html_www/group__ham__txn.html#ga680a26a4ed8fea77a8cafc53d2850055)

If Transactions were not enabled (with `HAM_ENABLE_TRANSACTIONS`), the
function will return `HAM_INV_PARAMETER`.

Using Transactions
------------------

A Transaction can be used with the following functions:

  * ham_db_insert
  * ham_db_erase
  * ham_db_find
  * ham_cursor_create

In all four cases, the second parameter is the Transaction handle. The
following example illustrates how to insert an item with a transactional
`ham_db_insert`; the use of the other three functions is very similar.
The changes to the Database are only written if the Transaction is
committed! If it is aborted or the application crashes, the changes are
not written.

    ham_txn_t *txn;
    if ((st = ham_txn_begin (&txn, db, 0))) {
      printf (“ham_txn_begin failed: %d (%s)\n”, st, ham_strerror (st));
      exit (–1);
    }

    st = ham_db_insert (db, txn, key, record, 0);
    if (st != HAM_SUCCESS) {
      printf (“ham_db_insert failed: %d (%s)\n”, st, ham_strerror (st));
      exit (–1);
    }

In case of `ham_cursor_create`, the Cursor will be “attached” to the
Transaction during its whole lifetime. You have to close the Cursor
before committing or aborting the Transaction, otherwise the commit or
abort fails with an error.

Committing a Transaction
------------------------

When committing a Transaction, it is written atomically to the Database.
The commit is fairly easy:

    ham_status_t 
    ham_txn_commit (ham_txn_t *txn, ham_u32_t flags);

[API reference for
ham_txn_commit](http://hamsterdb.com/public/scripts/html_www/group__ham__txn.html#ga106406656415985aae40a85abdfa777d)

Again, the flags are not yet used; set them to 0.

    st = ham_txn_commit (txn, 0);
    if (st != HAM_SUCCESS) {
      printf (“ham_txn_commit failed: %d (%s)\n”, st, ham_strerror (st));
      exit (–1);
    }

As mentioned above, the commit will fail with `HAM_CURSOR_STILL_OPEN` if
there are still Cursors attached to this Transaction.

Aborting a Transaction
----------------------

When aborting a Transaction, all changes are undone. Analog to the
commit, aborting a Transaction is simple:

    ham_status_t
    ham_txn_abort (ham_txn_t *txn, ham_u32_t flags);

[API reference for
ham_txn_abort](http://hamsterdb.com/public/scripts/html_www/group__ham__txn.html#ga9c08ad4fffe7f2b988593cf4c09c5116)

Again, the flags are not yet used; set them to 0.

    st = ham_txn_abort (txn, 0);
    if (st != HAM_SUCCESS) {
      printf (“ham_txn_commit failed: %d (%s)\n”, st, ham_strerror (st));
      exit (–1);
    }

As mentioned above, the abort will fail with `HAM_CURSOR_STILL_OPEN` if
there are still Cursors attached to this Transaction.
