The API of hamsterdb is simple to use. In this example, we create a new
Database and later insert some values, look them up and then delete them
again.

If you want to see a sample code you may find the file *samples/db1.c*
(or *samples/db6.cpp*, if you prefer C++) of interest.

Creating a new Database is a two-step process. Firstly, you must create
an Environment handle with `ham_env_create` or `ham_env_open`. Secondly,
use this handle to create a Database file with `ham_env_create_db`. The
functions are declared in hamsterdb.h as follows:

    ham_status_t
    ham_env_create_db (ham_env_t *env, ham_db_t **db, ham_u16_t name,
                ham_u32_t flags, ham_parameter_t *param);

[API reference:
ham_env_create_db](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#ga24245a31681e5987a0d71c04ff953ea3)

`ham_env_create_db` receives several obvious parameters (name, flags and
the file mode) and a list of non-obvious ones in `param`. These
non-obvious parameters include key size and other settings which are
only needed for advanced usage. The API reference and the FAQ have more
information about them. You can just set this parameter to *NULL* if it
is not required.

The `name` parameter is the unique identifier of the Database which will
be created. It must not be 0 or above 0xf000 and it must be unique in
the current Environment.

The `flags` parameter is a bit-wise ORed list of flags; they are
optional and can be set to zero. The API reference has a list of
available flags - i.e. whether the Database should support duplicate
keys or extended keys.

Here is the code to create a new file.

    #include <stdio.h> // for printf
    #include <stdlib.h> // for exit
    #include <ham/hamsterdb.h>
    
    int
    main (int argc, char **argv) {
      ham_status_t st;
      ham_db_t *db;
      ham_env_t *env;
      
      if ((st = ham_env_create (&env, “test.db”, 0, 0664, 0)) != HAM_SUCCESS) {
        printf ("error %d (%s)\n“, st, ham_strerror(st));
        exit (-1);
      }

      if ((st = ham_env_create_db(env, &db, 1, 0, 0)) != HAM_SUCCESS) {
        printf (”ham_env_create_db failed: %d (%s)\n", st, ham_strerror(st));
        exit (–1);
      }
      // …

In the sample code, the `flags` parameter is *NULL*; no flags are
specified. To get a list of all available flags, either see the
hamsterdb.h header file or the API reference of ham*env*create\_db.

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

To create a Record Number Database, call `ham_env_create` with the flag
`HAM_RECORD_NUMBER`.

Here is a small snippet showing how to create a Record Number Database:

    if ((st = ham_env_create_db(env, &db, 1, HAM_RECORD_NUMBER, 0)
            != HAM_SUCCESS) {
      printf ("ham_env_create_db failed: %d (%s)\n", st, ham_strerror(st));
      exit (–1);
    }
