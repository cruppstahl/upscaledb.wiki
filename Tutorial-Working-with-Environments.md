An Environment is a collection of multiple Databases. An Environment is
the “root entity” of hamsterdb. You need to create or open an
Environment to start working with Databases.

An Environment can either be file-based or in-memory based (but not both
at the same time).

Databases in an Environment are identified by an unsigned 16 bit wide
number. The values 0 and everything above 0xf000 are reserved.

The following chapter shows how to create or open Environments, how to
create, open, rename or delete Databases from Environment files, and
anything else you should learn in order to work with Environments.

For simple samples on how to use Environments see the file
*samples/db1.c*. For more complex samples see *samples/env1.c* (and
*samples/env3.cpp* if you prefer C++). These samples creates two
Databases - one for customers, one for orders. It fills them, and then
prints a list of all customers and their orders.

Creating a new Environment
--------------------------

The function `ham_env_create` is used to create a new Environment. It
allocates an Environment handle (of type `ham_env_t`). All functions are
declared in *include/ham/hamsterdb.h* as follows:

    ham_status_t
    ham_env_create (ham_env_t **env, const char *filename, ham_u32_t flags,
                ham_u32_t mode, const ham_parameter_t *param);

[API reference for
ham_env_create](http://hamsterdb.com/public/scripts/html_www/group__ham__env.html#ga033111f8bf983b5d6275ce84dce3d841)

The parameter `param` is a variable length parameter list; the
parameters `HAM_PARAM_PAGESIZE`, `HAM_PARAM_CACHESIZE` and
`HAM_PARAM_LOG_DIRECTORY` are supported. These parameters are all
explained in the header file or the API reference. If you do not want to
specify any of these parameters then simply pass *NULL*.

The `mode` specifies the file access rights for the newly created file.
On Linux and Unix, they are identical to the parameter you would give to
the chmod command to change the access rights. If you do not know what
to specify, an (octal) 0664 might be ok for you - this gives
read/write-rights to your own user and all users in the same group, and
read-only rights to anyone else. On Microsoft Windows, the `mode`
parameter is ignored.

Here’s the code for creating a hamsterdb Environment:

    #include <stdio.h> // for printf
    #include <stdlib.h> // for exit
    #include <ham/hamsterdb.h>
    
    int main (int argc, char **argv) {
      ham_status_t st;
      ham_env_t *env;
    
      if ((st = ham_env_create (env, “test.db”, 0, 0664, 0)) != HAM_SUCCESS) {
        printf ("error %d (%s)\n", st, ham_strerror (st));
        exit (–1);
      }
      // …
    }

### Creating In-Memory Environments

Environments do not have to be file-based, they can also reside in RAM.

While you gain better performance, it is not possible to open existing
Databases in an Environment (with `ham_env_open`), and as soon as you
close the Environment it is gone and there is no way to restore it.

To create an In-Memory Environment, call
`ham_env_create with the flag `HAM*IN*MEMORY`. Since In-Memory Databases are not written to disk, the filename parameter is ignored and can be __NULL__. Also, note that the cache size must be 0, and the flag `HAM*CACHE*STRICT@
is forbidden.

Here is a code snippet creating an In-Memory Environment:

    if ((st = ham_env_create (env, NULL, HAM_IN_MEMORY, 0, 0)) != HAM_SUCCESS) {
      printf ("error %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }

Opening an Environment
----------------------

The procedure of opening an Environment is again quite similar to
creating an Environment. The file is opened with `ham_env_open`.

    ham_status_t
    ham_env_open (ham_env_t **env, const char *filename,
                ham_u32_t flags, ham_parameter_t *param);

[API reference for
ham_env_open](http://hamsterdb.com/public/scripts/html_www/group__ham__env.html#ga4dbe3a84324f142a7c2344c33314d9b5)

`param` is a variable parameter list. Usually you can set this parameter
to *NULL*. See the section “Creating an Environment” for more
information about parameter lists.

You can specify the flag `HAM_READ_ONLY` to open the Environment in
read-only mode. In this mode it is not possible to create new Databases
or to rename existing Databases in this Environment. All write
modifications will fail with error `HAM_READ_ONLY`.

Creating a Database in an Environment
-------------------------------------

To create a new Database in an Environment, you need a valid Environment
handle. Then call `ham_env_create_db` with this Environment handle.

    ham_status_t
    ham_env_create_db (ham_env_t *env, ham_db_t **db, ham_u16_t name,
                ham_u32_t flags, ham_parameter_t *params);

[API reference of
ham_env_create_db](http://hamsterdb.com/public/scripts/html_www/group__ham__env.html#ga5934b6a7c9457afd0ff2c19dd9c6db15)

The third parameter of `ham_env_create_db` is the name of the new
Database – a unique identifier in this Environment. The values 0 and
everything above (including) 0xf000 are reserved and forbidden to use.

The last parameter of `ham_env_create_db`, `param`, is another variable
length parameter list. It’s worth pointing out that there is a number of
interesting settings that you can (should) set in order to improve the
performance of hamsterdb. More precisely, you can describe your key and
record data, and hamsterdb will automatically optimize its internal
memory structures for your data. These settings are optional - the
default usually works well enough. Here’s a list of possible options -
look at the API documentation of `ham_env_create_db` for a more
authoritative list.

The parameter `HAM_PARAM_KEY_TYPE` describes the key type; the following
values are available:

  * `HAM_TYPE_UINT8`: your keys are 8 bit (1 byte) characters
  * `HAM_TYPE_UINT16`: your keys are 16 bit (2 byte) numbers
  * `HAM_TYPE_UINT32`: your keys are 32 bit (4 byte) numbers
  * `HAM_TYPE_UINT64`: your keys are 64 bit (8 byte) numbers
  * `HAM_TYPE_REAL32`: your keys are 32 bit (single precision) floating
point numbers
  * `HAM_TYPE_REAL64`: your keys are 64 bit (double precision) floating
point numbers
  * `HAM_TYPE_BINARY`: your keys are arbitrary binary data, and sorted
with a built-in sort function based on memcmp (); use
`HAM_PARAM_KEY_SIZE` to specify a constant key size, otherwise the keys
have variable length
  * `HAM_TYPE_CUSTOM`: same as `HAM_TYPE_BINARY`, but uses a
user-provided callback function for sorting

In addition, you can optionally specify `HAM_PARAM_RECORD_SIZE` a fixed
record length, if all your records have the same size. If your record
size and key size are small enough, then hamsterdb will squeeze the
records into the Btree instead of allocating extra blob storage. This
can have a tremendous performance advantage. (You can use the tool
*ham*info\_ to check whether the records are stored inline or not.)

Here is a short example, copied from *samples/env1.c*. It creates a
database for 32bit (4 byte) numeric keys.

    #define DBNAME_CUSTOMER 1
    
    ham_db_t *db;
    ham_status_t st;
    ham_parameter_t param[] = {
      {HAM_PARAM_KEY_TYPE, HAM_TYPE_UINT32},
      {0, 0}
    };
    
    st = ham_env_create_db(env, &db, DBNAME_CUSTOMER, 0, &param[0]);
    if (st != HAM_SUCCESS) {
      printf ("error %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }

You can now use the Database handle as you normally do, i.e. for Cursor
operations or inserting/erasing values etc. To close the Database, use
`ham_db_close`.

#### Creating a Record Number Database

Record Number Databases automatically assign keys in ascending order to
newly inserted Database items. This can be compared to the
“auto-increment” column in an SQL database. The first item to be
inserted gets the key “1”, the second gets “2”, the third “3” etc.

These keys are automatically assigned by hamsterdb. Therefore, when
inserting items to a Record Number Database, `ham_db_insert` and
`ham_cursor_insert` expect either “empty” keys (with size 0 and data
pointing to *NULL*), or a user-allocated 8-byte key. The file
*samples/db4.c* demonstrates the use of Record Number Databases.

To create a Record Number Database, call `ham_env_create_db` with the
flag `HAM_RECORD_NUMBER`.

Here is a small snippet showing how to create a Record Number Database:

    st = ham_env_create_db(env, &db, DBNAME_CUSTOMER, HAM_RECORD_NUMBER, 0);
    if (st != HAM_SUCCESS) {
      printf ("error %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }

Opening a Database in an Environment
------------------------------------

To open an existing Database in an Environment, you need a valid
Environment handle. Then call `ham_env_open_db` with this handle.

    ham_status_t
    ham_env_open_db (ham_env_t *env, ham_db_t **db, ham_u16_t name, 
                ham_u32_t flags, ham_parameter_t *params);

The third parameter of `ham_env_open_db` is the name of the new
Database. This name was specified when creating the Database with
`ham_env_create_db`. If a Database with this name is not found, error
`HAM_DATABASE_NOT_FOUND` is returned.

    st = ham_env_open_db(env, &db, DBNAME_CUSTOMER, HAM_RECORD_NUMBER, 0);
    if (st != HAM_SUCCESS) {
      printf ("error %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }

You can now use the Database handle as you normally do, i.e. for Cursor
operations or inserting/erasing values etc. To close the Database, use
`ham_db_close`.

You cannot open the same Database several times. If you call
`ham_env_open_db` with a Database name which was already opened, status
code `HAM_DATABASE_ALREADY_OPEN` is returned.

Renaming a Database in an Environment
-------------------------------------

You can rename Databases in an Environment with `ham_env_rename_db`.
This function is declared as follows:

    ham_status_t
    ham_env_rename_db (ham_env_t *env, ham_u16_t oldname,
                ham_u16_t newname, ham_u32_t flags);

[API reference for
ham_env_rename_db](http://hamsterdb.com/public/scripts/html_www/group__ham__env.html#ga07a3749e3dfa88138c3056e5052bb96a)

No error occurs if the Database with the original name is already open.

The function returns `HAM_DATABASE_NOT_FOUND` if the Database with the
old name is not found, and `HAM_DATABASE_ALREADY_EXISTS` if a Database
with the new name already exists.

Removing a Database from an Environment
---------------------------------------

Unlike calls to `ham_env_rename_db`, `ham_env_erase_db` makes sure that
the Database, which you want to delete, is not open. If the Database is
still open, error `HAM_DATABASE_ALREADY_OPEN` is returned. Otherwise,
the Database is deleted from the Environment. This can be a costly
operation, because all the allocated file pages are moved to the
freelist, in order to reuse them at a later stage.

    ham_status_t
    ham_env_erase_db (ham_env_t *env, ham_u16_t name, ham_u32_t flags);

[API reference for
ham_env_erase\_db](http://hamsterdb.com/public/scripts/html_www/group__ham__env.html#ga4ceb71003291e9eabe2df7140c89610c)

It is not possible to call this function on an In-Memory Environment.
For In-Memory Environments, it is sufficient to just close the Database
with `ham_db_close`. This will immediately free all allocated memory
blocks.

Closing an Environment
----------------------

To close an Environment, use `ham_env_close`. The handle will be
invalidated, and all allocated resources are released.

The flag `HAM_AUTO_CLEANUP` automatically closes all open Databases (and
their Cursors) of this Environment. Otherwise you have to call
`ham_db_close` for each opened Database to avoid memory leaks.

    ham_status_t ham_env_close (ham_env_t *env, ham_u32_t flags);

[API reference for
ham_env_close](http://hamsterdb.com/public/scripts/html_www/group__ham__env.html#gaec7ee5ca832fa06438b4806ae5e096c4)

The following code will close the Environment handle and all associated
Database handles.

    st = ham_env_close (env, HAM_AUTO_CLEANUP);
    if (st != HAM*SUCCESS) {
      printf ("error %d (%s)\n", st, ham_strerror (st));
      exit (–1);
    }

