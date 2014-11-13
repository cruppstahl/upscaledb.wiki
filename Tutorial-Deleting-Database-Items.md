Deleting Database Items
=======================

The API function `ham_db_erase` deletes a Database item. It receives
four parameters: a Database handle, a Transaction handle, the key of the
item which will be deleted and flags. The flags are currently not used
and should be set to *NULL*.

The second parameter of `ham_db_erase` is a Transaction handle; if you
do not use Transactions, then set this parameter to *NULL*. Transactions
are covered in a later chapter.

pre. ham*status*t\
ham*db*erase (ham*db*t **db, ham*txn*t**txn, ham*key*t \*key, ham*u32*t
flags);

[API reference for
ham*db*erase](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#ga79acbb3f8c06f28b089b9d86cae707db)

The following example deletes the item with the key [color]()

pre. ham*status*t st;\
ham*key*t key;\
memset (&key, 0, sizeof (key));\
key.data=“color”;\
key.size=strlen (key.data)+1; /\* +1 to include the terminating zero
\*/\
.\
if ((st=ham*db*erase (db, NULL, &key, 0))!=HAM*SUCCESS) {\
 printf \\n", st, ham*strerror (st));\
 exit (–1);\
}

If you followed the tutorial, the item “color”/“green” is now deleted
from the Database. A subsequent `ham_db_find` (covered in the next
chapter) on that value will fail with `HAM_KEY_NOT_FOUND`.

If you try to delete an item which does not exist, hamsterdb will return
HAM*KEY*NOT\_FOUND.
