Opening a Database
==================

Opening an existing Database is very similar to creating a new one. To
open the Database you have to use the API function `ham_env_open_db`.

    ham_status_t
    ham_env_open_db (ham_env_t *env, ham_db_t **db, ham_u16_t name,
                ham_u32_t flags, ham_parameter_t *parameter);

[API reference
ham_env_open_db](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#ga7b1ae31472d71ae215249295457d23f9)

The parameters are very similar to `ham_env_create_db`.

There is one flag which might be useful from time to time:
`HAM_READ_ONLY` . This flag opens the Database for read-only access, and
all write modifications (inserting or deleting items) fail with the
error `HAM_READ_ONLY`. Other flags are explained in the API reference.

`ham_env_open_db` also uses variable length parameter lists, but this
parameter is currently not used, therefore it must be set to NULL.
