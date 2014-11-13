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

pre. ham*status*t\
ham*cursor*create (ham*cursor*t ****cursor, ham*db*t**db,
ham*txn*t**txn, ham*u32*t flags);

[API reference of
ham*cursor*create](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#ga37c8ab3ca9b6005de5cb2c48659fa67f)

And here is an example of the usage; it creates a Cursor which can
operate on the Database db:

pre. ham*cursor*t \*cursor;\
ham*status*t st;\
if ((st=ham*cursor*create (&cursor, db, NULL, 0))) {\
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

pre. ham*status*t\
ham*cursor*move (ham*cursor*t **cursor, ham*key*t**key, \
 ham*record*t \*record, ham*u32*t flags);

[API reference of
ham*cursor*move](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#gabed22a217e561c77850928292409d8b8)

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

pre. ham*cursor*t \*cursor;\
ham*status*t st;\
ham*key*t key;\
.\
if ((st = ham*cursor*create (&cursor, db, NULL, 0)))\
 ; // handle error\
.\
while (1) {\
 st = ham*cursor*move (cursor, &key, NULL, HAM*CURSOR*NEXT);\
 if (st != HAM*STATUS*OK) {\
 if (st==HAM*KEY*NOT\_FOUND)\
 break; // reached the end of the database\
 else\
 printf (“database error: %d\\n”, st);\
 exit (–1);\
 }\
 printf (“key: %s\\n”, (char \*)key.data);\
}

Since we are only interested in the keys of the Database items, we do
not request the record. Therefore, the third parameter of
ham*cursor*move is set to *NULL*.

`ham_cursor_move` will return `HAM_KEY_NOT_FOUND` if the Cursor points
to the last item in the Database and the next item is requested, or if
the Cursor points to the first item and the previous item is requested.

Inserting Database Items with Cursors
-------------------------------------

`ham_cursor_insert` behaves the same as `ham_insert`. If the item is
inserted successfully, the Cursor will point to the new item. Otherwise,
the Cursor is not modified. Here is the declaration of
`ham_cursor_insert`:

pre. ham*status*t\
ham*cursor*insert (ham*cursor*t **cursor, ham*key*t**key, \
 ham*record*t \*record, ham*u32*t flags);

[API reference of
ham*cursor*insert](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#ga4e2861736763d02a2a04f01ee787c37a)

And here is an example of the usage; it returns the key “hello” and the
record [world]()

pre. ham*key*t key;\
ham*record*t record;\
ham*status*t st;\
memset (&key, 0, sizeof (key));\
key.data=“hello”;\
key.size=strlen (key.data)+1; /\* +1 for the terminating zero-byte **/\
.\
memset );\
record.data=“world”;\
record.size=strlen +1; /** +1 for the terminating zero-byte \*/\
.\
if ((st=ham*cursor*insert (cursor, &key, &record, 0))) {\
 // …

Looking up Database Items with Cursors
--------------------------------------

You can use Cursors to search for Database records. The function
`ham_cursor_find` tries to search for a key, and positions the Database
cursor on the item with this key. If the item is not found, the Cursor
is not modified. The flags parameter is unused - set it to 0.

pre. ham*status*t\
ham*cursor*find (ham*cursor*t **cursor, ham*key*t**key, ham*record*t
\*record, ham*u32*t flags);

[API reference of
ham*cursor*find](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#gabb460b8b80d67f574388519576b2c251)

When the Cursor points to a Database item, you can delete the item (with
`ham_cursor_erase`) or overwrite the record (with
`ham_cursor_overwrite`).

Overwriting Database Items with Cursors
---------------------------------------

To overwrite the record of the current item, call `ham_cursor_overwrite`
with a pointer to a `ham_record_t` structure which contains the new
record. The third parameter, flags, is unused; set it to 0 .

pre. ham*status*t\
ham*cursor*overwrite (ham*cursor*t **cursor, ham*record*t**record,
ham*u32*t flags);

[API reference of
ham*cursor*overwrite](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#gae9da6fd465aff00e6b0076ba8f203287)

If you try to overwrite an item while the Cursor does not point to an
item, hamsterdb returns `HAM_CURSOR_IS_NIL`.

Deleting Database Items with Cursors
------------------------------------

To delete a record using a Cursor, position the Cursor on the record you
want to delete, then call `ham_cursor_erase`. The third parameter,
flags, is unused; set it to 0.

pre. ham*status*t\
ham*cursor*erase (ham*cursor*t \*cursor, ham*u32*t flags);

[API reference of
ham*cursor*erase](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#gaf7f093b157f1d98df93fb7358e677cac)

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

pre. ham*status*t\
ham*cursor*clone (ham*cursor*t **src, ham*cursor*t**\*dest);

[API reference for
ham*cursor*clone](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#gafdf11f0a6098ff4754231cd14cc59984)

Cloning Cursors is a very cheap operation and does not cost any
performance.

Closing a Database Cursor
-------------------------

When you finished working with a Database Cursor, you have to close and
free it. This will prevent memory leaks. All Cursors must be closed
before the Database is closed.

pre. ham*status*t\
ham*cursor*close (ham*cursor*t \*cursor);

[API reference of
ham*cursor*close](http://hamsterdb.com/public/scripts/html_www/group__ham__cursor.html#ga260674c75512d6fe2c10b86e82aabf2b)
