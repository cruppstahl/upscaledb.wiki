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

Transaction support in hamsterdb Embedded Storage 1.x
-----------------------------------------------------

hamsterdb Embedded Storage Version 1.x only offers limited support for
Transactions: there can only be one Transaction at a time. If one
Transaction is created with `ham_txn_begin`, a subsequent
`ham_txn_begin` will fail with `HAM_LIMITS_REACHED` until the first
Transaction is either aborted (with `ham_txn_abort`) or committed (with
`ham_txn_commit`).

This rule applies also for functions which create their own temporary
Transaction. These functions will fail, if another Transaction is
active. Consider the following snippet (error handling omitted):

pre. ham*txn*t \*txn;\
// create a new transaction\
ham*txn*begin (&txn, db, 0);\
// insert an item WITHOUT a transaction - this will fail!\
ham\_insert (db, 0, key, record, 0);

The call to `ham_insert` will create its own, temporary Transaction. The
function will therefore fail with `HAM_LIMITS_REACHED`. The following
functions create temporary Transactions, unless no other Transaction was
explicitly specified: `ham_insert`, `ham_find`, `ham_erase` and
`ham_cursor_create`. The function `ham_env_erase_db` will also create a
temporary Transaction.

Transaction support in hamsterdb Embedded Storage 2.x
-----------------------------------------------------

hamsterdb 2.x allows an unlimited number of Transactions to be created
in parallel. The Transactions do not block each other in a traditional
sense (i.e. they do not block access to the database pages). However, if
a Transaction tries to read or modify a key that is currently modified
in another active Transaction then the error `HAM_TXN_CONFLICT` is
returned. hamsterdb 2.x implements the “read-committed” isolation level.

A Transaction is created with `ham_txn_begin`; the interface of
`ham_txn_begin` differs from the one in 1.x. All other functions
(`ham_txn_abort`, `ham_txn_commit` etc) did not change.

This Tutorial will continue to use the interface of hamsterdb Embedded
Storage 2.x.

Enabling Transactions
---------------------

Transaction support has to be explicitly enabled with the flag
`HAM_ENABLE_TRANSACTIONS` when creating or opening an Environment or a
Database. The support for Transactions comes with a certain cost
regarding performance, because it implicitly enables logging/recovery.
The following code enables the use of Transactions:

pre. st=ham*env*create (&env, “test.db”, HAM*ENABLE*TRANSACTIONS, 0644,
0);\
if (st!=HAM*SUCCESS) {\
 printf \\n", st, ham*strerror (st));\
 exit (–1);\
}

Beginning a new Transaction
---------------------------

A new Transaction can be started with `ham_txn_begin`. The parameter
`reserved` is unused and should be set to NULL. The flags are also
unused and should be set to 0. The `name` is optional and can later be
retrieved with `ham_txn_get_name`.

pre. ham*status*t \
ham*txn*begin (ham*txn*t ****txn, ham*env*t**env, const char**name, void
\*reserved, ham*u32*t flags);

[API reference for
ham*txn*begin](http://hamsterdb.com/public/scripts/html_www/group__ham__txn.html#ga680a26a4ed8fea77a8cafc53d2850055)

If Transactions were not enabled (with `HAM_ENABLE_TRANSACTIONS`), the
function will return `HAM_INV_PARAMETER`.

Using Transactions
------------------

A Transaction can be used with the following functions:

\* ham*db*insert\
 \* ham*db*erase\
 \* ham*db*find\
 \* ham*cursor*create

In all four cases, the second parameter is the Transaction handle. The
following example illustrates how to insert an item with a transactional
`ham_db_insert`; the use of the other three functions is very similar.
The changes to the Database are only written if the Transaction is
committed! If it is aborted or the application crashes, the changes are
not written.

pre. ham*txn*t \*txn; \
if ((st=ham*txn*begin (&txn, db, 0))) {\
 printf (“ham*txn*begin failed: %d (%s)\\n”, st, ham\_strerror (st));\
 exit (–1);\
}

pre. st=ham*db*insert (db, txn, key, record, 0);\
if (st!=HAM*SUCCESS) {\
 printf \\n", st, ham*strerror (st));\
 exit (–1);\
}

In case of `ham_cursor_create`, the Cursor will be “attached” to the
Transaction during its whole lifetime. You have to close the Cursor
before committing or aborting the Transaction, otherwise the commit or
abort fails with an error.

Committing a Transaction
------------------------

When committing a Transaction, it is written atomically to the Database.
The commit is fairly easy:

pre. ham*status*t \
ham*txn*commit (ham*txn*t \*txn, ham*u32*t flags) ;

[API reference for
ham*txn*commit](http://hamsterdb.com/public/scripts/html_www/group__ham__txn.html#ga106406656415985aae40a85abdfa777d)

Again, the flags are not yet used; set them to 0.

pre. st=ham*txn*commit (txn, 0);\
if (st!=HAM*SUCCESS) {\
 printf \\n", st, ham*strerror (st));\
 exit (–1);\
}

As mentioned above, the commit will fail with `HAM_CURSOR_STILL_OPEN` if
there are still Cursors attached to this Transaction.

Aborting a Transaction
----------------------

When aborting a Transaction, all changes are undone. Analog to the
commit, aborting a Transaction is simple:

pre. ham*status*t \
ham*txn*abort (ham*txn*t \*txn, ham*u32*t flags) ;

[API reference for
ham*txn*abort](http://hamsterdb.com/public/scripts/html_www/group__ham__txn.html#ga9c08ad4fffe7f2b988593cf4c09c5116)

Again, the flags are not yet used; set them to 0.

pre. st=ham*txn*abort (txn, 0);\
if (st!=HAM*SUCCESS) {\
 printf \\n", st, ham*strerror (st));\
 exit (–1);\
}

As mentioned above, the abort will fail with `HAM_CURSOR_STILL_OPEN` if
there are still Cursors attached to this Transaction.
