Working with Duplicate Keys
===========================

Starting with version 0.4.6, hamsterdb supports duplicate keys. A key is
a duplicate of another key if both keys are equal. Duplicate keys can be
used to model 1:n relationships, where i.e. one customer ID has multiple
order IDs. The sample *samples/env2.c* demonstrates how to use duplicate
keys to map orders to customers.

The following section gives an overview on the usage of duplicate keys.

Enabling Duplicate Keys
-----------------------

Duplicate keys have to be enabled when the Database is created with
`ham_create_ex` or `ham_env_create_db`. The flag is called
`HAM_ENABLE_DUPLICATES`.

    if ((st = ham_env_create_db(env, &db, 1, HAM_ENABLE_DUPLICATE_KEYS)
                    != HAM_SUCCESS) {
      printf ("ham_env_create_db failed: %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }

Inserting Duplicate Keys
------------------------

To insert a duplicate key, call `ham_db_insert` or `ham_cursor_insert`
with the flag `HAM_DUPLICATE`. If you do not specify this flag and the
key already exists, the status `HAM_DUPLICATE_KEY` is returned. If the
flag is specified, but the key does not yet exist, it is inserted just
as if the flag was not specified.

Note that you can modify the order of the inserted records by specifying
one of the flags `HAM_DUPLICATE_INSERT_BEFORE`,
`HAM_DUPLICATE_INSERT_AFTER`, `HAM_DUPLICATE_INSERT_FIRST` or
`HAM_DUPLICATE_INSERT_LAST` to `ham_cursor_insert`. The default is
`HAM_DUPLICATE_INSERT_LAST`, which is also the behaviour of
`ham_db_insert`.

The following snippet inserts five duplicate keys.

    ham_key_t key = ham_make_key("numbers", strlen("numbers") + 1);
    ham_record_t record = {0};

    for (int i = 0; i < 5; i++) {
      record.data = &i;
      record.size = sizeof (i);
      if ((st = ham_db_insert (db, NULL, &key, &record, HAM_DUPLICATE))
                        != HAM_SUCCESS) {
        printf ("ham_db_insert failed: %d (%s)\n", st, ham_strerror (st));
        exit (–1);
      }
    }

Traversing Duplicate Keys
-------------------------

Duplicate keys and their records can only be traversed with a Cursor;
`ham_db_find` always returns the first duplicate record.

The default behaviour of `ham_cursor_move` is to traverse also all
duplicate keys. However, duplicate keys can be omitted by specifying the
flag `HAM_SKIP_DUPLICATES`, and the Cursor can be forced to only step
through duplicates of the current key with the flag
`HAM_ONLY_DUPLICATES` (in this case, `ham_cursor_move` returns
`HAM_KEY_NOT_FOUND` if the last duplicate key is reached).

The following snippet moves a Cursor to the first duplicate with the key
“numbers”, and then traverses all duplicates of this key.

    key.data = “numbers”;
    key.size = strlen (key.data) + 1; /* +1 for the terminating zero-byte */

    if ((st = ham_cursor_find (cursor, &key, 0, 0)) != HAM_SUCCESS)
      ; // handle error

    do {
      // print the current record
      printf("%s\n", (const char *)record.data);
      // move to the next record
      st = ham_cursor_move(cursor, 0, &record, 0);
    } while (st == HAM_SUCCESS);

Replacing Duplicate Keys
------------------------

The records of a duplicate key can be overwritten with
`ham_cursor_overwrite`. There is no difference between overwriting a
record of a duplicate key and a non-duplicate key. If `ham_db_insert` is
used with the flag `HAM_OVERWRITE`, only the first duplicate record is
overwritten.

Get the Number of Duplicate Keys
--------------------------------

You can always check the number of duplicate keys with
`ham_cursor_get_duplicate_count`. Move a Cursor to the key (either with
`ham_cursor_find` or `ham_cursor_move`), and call
`ham_cursor_get_duplicate_count`. If a key does not have duplicates,
`ham_cursor_get_duplicate_count` will return 1 in its count parameter.
Otherwise it returns the number of duplicate keys.

    ham_status_t
    ham_cursor_get_duplicate_count (ham_cursor_t *cursor,
                ham_size_t *count, ham_u32_t flags);

[API reference for
ham_cursor_get_duplicate_count](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#ga4f17e3304e9d5cbe30a7798bf719cfc6)

Here is an example which prints the number of duplicate keys of the item
identified by “numbers”.

    ham_size_t count;
    memset (&key, 0, sizeof (key));
    key.data = “numbers”;
    key.size = strlen (key.data) + 1; /* +1 for the terminating zero-byte */

    if ((st = ham_cursor_find (cursor, &key, &rec, 0)) != HAM_SUCCESS)
      ; // handle error
    if ((st = ham_cursor_get_duplicate_count (cursor, &count, 0)) != HAM_SUCCESS)
      ; // handle error
    printf (“key ‘numbers’ has %d duplicate keys\n”, (int)count);

Deleting Duplicate Keys
-----------------------

In this case, `ham_db_erase` and `ham_cursor_erase` behave differently.
`ham_db_erase` deletes the key and all duplicate records at once.
`ham_cursor_erase` only deletes the duplicate to which it points.

    if ((st = ham_cursor_erase (cursor, 0)) != HAM_SUCCESS)
      ; // handle error

