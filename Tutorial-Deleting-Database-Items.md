Deleting Database Items
=======================

The API function `ham_db_erase` deletes a Database item. It receives
four parameters: a Database handle, a Transaction handle, the key of the
item which will be deleted and flags. The flags are currently not used
and should be set to *NULL*.

The second parameter of `ham_db_erase` is a Transaction handle; if you
do not use Transactions, then set this parameter to *NULL*. Transactions
are covered in a later chapter.

    ham_status_t
    ham_db_erase(ham_db_t *db, ham_txn_t *txn, ham_key_t *key, ham_u32_t flags);

[API reference for
ham_db_erase](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#ga79acbb3f8c06f28b089b9d86cae707db)

The following example deletes the item with the key [color]()

    ham_status_t st;
    // key length is strlen("color") + 1 (including zero byte)
    ham_key_t key = ham_make_key((void *)"color", 6);

    if ((st = ham_db_erase(db, NULL, &key, 0)) != HAM_SUCCESS) {
      printf ("error %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }

If you followed the tutorial, the item “color”/“green” is now deleted
from the Database. A subsequent `ham_db_find` (covered in the next
chapter) on that value will fail with `HAM_KEY_NOT_FOUND`.

If you try to delete an item which does not exist, hamsterdb will return
`HAM_KEY_NOT_FOUND`.
