Inserting Database Items
========================

Unlike a relational database management system (RDBMS), hamsterdb does
not know about the “schema” or the layout of your keys and records. In a
RDBMS, the type of a column is specified in the SQL statement which
creates the colum. For hamsterdb, a key and a record are just two byte
arrays of variable length.

To insert such a key/record pair, the caller has to create two
structures - one for the key and one for the record, initialize them and
then call `ham_db_insert`. (You can also use Database Cursors to insert
keys; Database Cursors are explained in a later chapter.)

The second parameter of `ham_db_insert` is a Transaction handle; if you
do not use Transactions, then set the argument to *NULL*. Transactions
are also covered in a later chapter.

The third parameter, `flags`, can be set to 0. There are two optional
(exclusive) flags: `HAM_DUPLICATE` inserts a duplicate of this key, if
the key already exists. Duplicate keys are covered in a later chapter.
`HAM_OVERWRITE` will overwrite the key with the new record if the key
already exists. If none of these flags is specified, `ham_insert` will
fail with error `HAM_DUPLICATE_KEY` if you insert a key which already
exists.

    ham_status_t
    ham_db_insert (ham_db_t *db, ham_txn_t *txn, ham_key_t *key,
                    ham_record_t *record, ham_u32_t flags);

[API reference for
ham_db_insert](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#ga5bb99ca3c41f069db310123253c1c1fb)

It is important that you initialize the ham_key_t and ham_record_t
structures with zeroes before setting the values, or with `ham_make_key` and
`ham_make_record`. The following code initializes a key/record pair with
the strings “color”/“green” and inserts them.

    ham_key_t key = ham_make_key((void *)"color", strlen("color") + 1);
    ham_record_t record = ham_make_record((void *)"color", strlen("color") + 1);

    if ((st = ham_db_insert (db, NULL, &key, &record, 0)) != HAM_SUCCESS) {
      printf ("error %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }
