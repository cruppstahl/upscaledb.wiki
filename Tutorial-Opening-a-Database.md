Opening a Database
==================

Opening an existing Database is very similar to creating a new one. To
open the Database you have to use the API function `ham_env_open_db`.

pre. \
ham*status*t\
ham*env*open\_db (ham*env*t **env, ham*db*t****db, ham*u16*t name,
ham*u32*t flags, \
 ham*parameter*t**parameter);

[API reference
ham*env*open\_db](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#ga7b1ae31472d71ae215249295457d23f9)

The parameters are very similar to `ham_env_create_db`.

There is one flag which might be useful from time to time:
`HAM_READ_ONLY` . This flag opens the Database for read-only access, and
all write modifications (inserting or deleting items) fail with the
error `HAM_READ_ONLY`. Other flags are explained in the API reference.

`ham_env_open_db` also uses variable length parameter lists, but this
parameter is currently not used, therefore it must be set to NULL.
