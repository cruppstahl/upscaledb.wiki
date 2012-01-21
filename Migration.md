This document describes the migration path from hamsterdb 1.x to hamsterdb 2.x.

### File Format

The file formats of 1.x and 2.x are identical.

### Syntactic changes (API)

hamsterdb 2.x has a new interface for creating Transactions.

Old API:

    ham_status_t ham_txn_begin(ham_txn_t **txn, ham_db_t *db, ham_u32_t flags);

New API:

    ham_status_t ham_txn_begin(ham_txn_t **txn, ham_env_t *env, const char *name, void *reserved, ham_u32_t flags);

`name` and `reserved` are optional and can be set to NULL. The simplest way to migrate your code to 2.x is therefore to use `ham_txn_begin` in the following way:

    ham_txn_t *txn;
    ham_status_t status = ham_txn_begin(&txn, ham_get_env(db), 0, 0, 0);

### Semantic changes

There are a few semantic changes in hamsterdb 2. All of them are related to Transactions. 

1. You can now use as many Transactions in parallel as you want.

2. A Transaction is now "owned" by the Environment, not by a Database. This means you're no longer allowed to close a Database which is modified by a currently active Transaction. In this case, `ham_close` will return error `HAM_TXN_STILL_ACTIVE`. It is therefore very important to always check the return value of `ham_close`. 

### When you should NOT migrate...

Hamsterdb 2.x has an ANSI C interface (just like hamsterdb 1.x). However, the internal implementation of 2.x is in C++. If you're using hamsterdb on an embedded platform which does NOT have a C++ compiler then continue using 1.x. 1.x will be maintained as long as it is in use.