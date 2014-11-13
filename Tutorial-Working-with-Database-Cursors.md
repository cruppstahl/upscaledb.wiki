Working with Database Cursors
=============================

A Database Cursor (C++ programmers may prefer the term “iterator”) is a
pointer to a Database item. You can use it to traverse the Database and
to enumerate all items. You can enumerate items from front to back or
vice versa. You can also use a Cursor to look up a key, or to overwrite,
delete and insert items.

This chapter explains how to create and use Database Cursors.

Creating a Database Cursor
--------------------------

Cursors are managed using a `ham_cursor_t` structure. You allocate such
a Cursor structure with the `ham_cursor_create` method. The first
parameter is always the ham*db*t handle of the Database on which this
Cursor operates.

The second parameter of `ham_cursor_create` is a Transaction handle; if
you do not use Transactions, then set this parameter to *NULL*.
Transactions are covered in a later chapter.

The third third parameter is not yet used; always set it to *zero*. Here
is the declaration of the function:

    ham_status_t
    ham_cursor_create (ham_cursor_t **cursor, ham_db_t *db,
                ham_txn_t *txn, ham_u32_t flags);

[API reference of
ham_cursor_create](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#ga37c8ab3ca9b6005de5cb2c48659fa67f)

And here is an example of the usage; it creates a Cursor which can
operate on the Database db:

    ham_cursor_t *cursor;
    ham_status_t st;
    if ((st = ham_cursor_create (&cursor, db, NULL, 0))) {
      // …

After creation, the new Cursor does not point to any item in the
Database.

Moving Database Cursors
-----------------------

The new Cursor is not yet of much use. Since it does not point to an
item, some operations (i.e. deleting the current item) will fail. To use
the Cursor, we have to position it on an item.

With `ham_cursor_move`, you can move the Cursor to the first, last, next
or previous item in the Database. Here is the declaration of the
function:

    ham_status_t
    ham_cursor_move (ham_cursor_t *cursor, ham_key_t *key,
            ham_record_t *record, ham_u32_t flags);

[API reference of
ham_cursor_move](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#gabed22a217e561c77850928292409d8b8)

This function sets the Cursor to the type which is specified in the
flags. This can be one of `HAM_CURSOR_FIRST`, `HAM_CURSOR_LAST`,
`HAM_CURSOR_NEXT` or `HAM_CURSOR_PREVIOUS`.

If you do not specify any direction, the Cursor will remain at the
current position. (This behavior can be used to retrieve the key or
record of the current item.)

If a Cursor does not point to a Database item, and you move it to
`HAM_CURSOR_NEXT` (or `HAM_CURSOR_PREVIOUS`), hamsterdb will
automatically move the Cursor to the first (or last) element.

The key and record parameters are optional. After moving the Cursor, the
key and the record of the new Database item will be retrieved copied to
key and/or record, if key and/or record are not *NULL*.

This short example creates a Cursor and traverses the Database from the
first to the last element, printing every Database key. (It is assumed
that the key is of type char \*, and can be printed with printf (“%s”)).
Since the record of each item is not used, it is not retrieved.

    ham_cursor_t *cursor;
    ham_status_t st;
    ham_key_t key;

    if ((st = ham_cursor_create (&cursor, db, NULL, 0)))
      // handle error...

    while (1) {
      st = ham_cursor_move (cursor, &key, NULL, HAM_CURSOR_NEXT);
      if (st != HAM_STATUS_OK) {
        if (st != HAM_KEY_NOT_FOUND)
          printf (“database error: %d\n”, st);
        exit (–1);
      }
      printf (“key: %s\n”, (char *)key.data);
    }

Since we are only interested in the keys of the Database items, we do
not request the record. Therefore, the third parameter of
`ham_cursor_move` is set to *NULL*.

`ham_cursor_move` will return `HAM_KEY_NOT_FOUND` if the Cursor points
to the last item in the Database and the next item is requested, or if
the Cursor points to the first item and the previous item is requested.

Inserting Database Items with Cursors
-------------------------------------

`ham_cursor_insert` behaves the same as `ham_insert`. If the item is
inserted successfully, the Cursor will point to the new item. Otherwise,
the Cursor is not modified. Here is the declaration of
`ham_cursor_insert`:

    ham_status_t
    ham_cursor_insert (ham_cursor_t *cursor, ham_key_t *key,
            ham_record_t *record, ham_u32_t flags);

[API reference of
ham_cursor_insert](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#ga4e2861736763d02a2a04f01ee787c37a)

And here is an example of the usage; it inserts the key “hello” and the
record "world".

    ham_key_t key = ham_make_key("hello", strlen("hello") + 1);
    ham_record_t record = ham_make_record("world", strlen("world") + 1);

    if ((st = ham_cursor_insert (cursor, &key, &record, 0))) {
      // …

Looking up Database Items with Cursors
--------------------------------------

You can use Cursors to search for Database records. The function
`ham_cursor_find` tries to search for a key, and positions the Database
cursor on the item with this key. If the item is not found, the Cursor
is not modified. The flags parameter is unused - set it to 0.

    ham_status_t
    ham_cursor_find (ham_cursor_t *cursor, ham_key_t *key,
                ham_record_t *record, ham_u32_t flags);

[API reference of
ham_cursor_find](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#gabb460b8b80d67f574388519576b2c251)

When the Cursor points to a Database item, you can delete the item (with
`ham_cursor_erase`) or overwrite the record (with
`ham_cursor_overwrite`).

Overwriting Database Items with Cursors
---------------------------------------

To overwrite the record of the current item, call `ham_cursor_overwrite`
with a pointer to a `ham_record_t` structure which contains the new
record. The third parameter, flags, is unused; set it to 0.

    ham_status_t
    ham_cursor_overwrite (ham_cursor_t *cursor, ham_record_t *record,
                ham_u32_t flags);

[API reference of
ham_cursor_overwrite](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#gae9da6fd465aff00e6b0076ba8f203287)

If you try to overwrite an item while the Cursor does not point to an
item, hamsterdb returns `HAM_CURSOR_IS_NIL`.

Deleting Database Items with Cursors
------------------------------------

To delete a record using a Cursor, position the Cursor on the record you
want to delete, then call `ham_cursor_erase`. The third parameter,
flags, is unused; set it to 0.

    ham_status_t
    ham_cursor_erase (ham_cursor_t *cursor, ham_u32_t flags);

[API reference of
ham_cursor_erase](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#gaf7f093b157f1d98df93fb7358e677cac)

If you try to delete an item, but the Cursor does not point to an item,
hamsterdb returns `HAM_CURSOR_IS_NIL`.

If the delete operation was successful, the Cursor will be uninitialized
and not point to any item at all.

Cloning a Database Cursor
-------------------------

hamsterdb provides a function for cloning an existing Cursor.
`ham_cursor_clone` creates an exact copy of a cursor which points to the
same Database item as the original Cursor and is part of the same
Transaction.

    ham_status_t
    ham_cursor_clone (ham_cursor_t *src, ham_cursor_t **dest);

[API reference for
ham_cursor_clone](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#gafdf11f0a6098ff4754231cd14cc59984)

Cloning Cursors is a very cheap operation and does not cost any
performance.

Closing a Database Cursor
-------------------------

When you finished working with a Database Cursor, you have to close and
free it. This will prevent memory leaks. All Cursors must be closed
before the Database is closed.

    ham_status_t
    ham_cursor_close (ham_cursor_t *cursor);

[API reference of
ham_cursor_close](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#ga260674c75512d6fe2c10b86e82aabf2b)
