Looking up Database Items
=========================

The function for looking up Database items is called `ham_db_find`. This
function receives five parameters, of which one (flags) is unused and
always set to 0. The third parameter (key) receives a pointer to an
initialized `ham_key_t` structure. If the key is found, the record of
this key is returned in parameter four (record).

The second parameter of `ham_db_find` is a Transaction handle; if you do
not use Transactions, then set this parameter to *NULL*. Transactions
are covered in a later chapter.

    ham_status_t
    ham_db_find (ham_db_t *db, ham_txn_t *txn, ham_key_t *key,
                ham_record_t *record, ham_u32_t flags);

[API reference for
ham_db_find](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#ga1385b79dab227fda11bbc80ceb929233)

The following example looks up the key [color]()

    ham_status_t st;
    ham_key_t key = ham_make_key((void *)"color", strlen("color") + 1);;
    ham_record_t record = {0};

    if ((st = ham_db_find (db, NULL, &key, &record, 0)) != HAM_SUCCESS) {
      printf ("error %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }

If you followed the tutorial, `ham_db_find` returns error
`HAM_KEY_NOT_FOUND`, because we deleted the key “color” in the previous
chapter. If you did NOT delete the key, `record.data` will now point to
the string “green” and `record.size` will be 6 (it includes the
terminating zero byte).

Please bear in mind that `record.data` is a temporary pointer which is
allocated by hamsterdb. Other calls to hamsterdb API functions can
overwrite this pointer. If you want to avoid this behaviour you can
either allocate the pointer on your own and set the flag
`HAM_RECORD_USER_ALLOC`. In this case it is your responsibility to make
sure that the allocated memory is actually large enough for the data.
Alternatively you can use Transactions, and the `record.data` pointer is
stored in the Transaction object. Especially when using multiple threads
it makes sense to have each Thread manipulate its own Transaction
object.

    memset (&record, 0, sizeof (record));
    record.flags = HAM_RECORD_USER_ALLOC;
    record.data = malloc(64);

    if ((st = ham_db_find (db, NULL, &key, &record, 0)) != HAM_SUCCESS) {
      printf ("error %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }
