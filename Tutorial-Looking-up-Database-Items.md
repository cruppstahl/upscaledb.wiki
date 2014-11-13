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

pre. ham*status*t\
ham*db*find (ham*db*t **db, ham*txn*t**txn, ham*key*t **key,\
 ham*record*t**record, ham*u32*t flags);

[API reference for
ham*db*find](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#ga1385b79dab227fda11bbc80ceb929233)

The following example looks up the key [color]()

pre. ham*status*t st;\
ham*key*t key;\
ham*record*t record;\
memset (&key, 0, sizeof (key));\
memset (&record, 0, sizeof (record));\
key.data=“color”;\
key.size=strlen (key.data)+1; /\* +1 for the terminating zero-byte \*/\
.\
if ((st=ham*db*find (db, NULL, &key, &record, 0))!=HAM*SUCCESS) {\
 printf \\n", st, ham*strerror (st));\
 exit (–1);\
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

pre. memset (&record, 0, sizeof (record));\
record.flags=HAM*RECORD*USER*ALLOC;\
record.data=malloc ;\
.\
if )!=HAM*SUCCESS) {\
 // …\
}
