Since 2.1.8 hamsterdb supports analytical functions which are directly executed in the Btree and extremely fast. These functions are still experimental, which means that their interface can change in the next releases(s).

### hola - hamsterdb on-line analytics

The hola API is a set of public functions which can perform analytical calculations. They are declared in the header file `ham/hamsterdb_ola.h` (<a href="https://github.com/cruppstahl/hamsterdb/blob/master/include/ham/hamsterdb_ola.h" target="_blank">show file</a>).

```
    HAM_EXPORT ham_status_t HAM_CALLCONV
    hola_count(ham_db_t *db, ham_txn_t *txn, hola_result_t *result);
```

`hola_count` is the equivalent of the SQL COUNT operation. It counts all keys of a database and includes duplicate keys (if available). The result of the operation is stored in `result.u.result_u64` (`hola_result_t` is a union).

```
    HAM_EXPORT ham_status_t HAM_CALLCONV
    hola_count_distinct(ham_db_t *db, ham_txn_t *txn, hola_result_t *result);
```

Same as above, but does not include duplicate keys (SQL: COUNT DISTINCT).


```
    HAM_EXPORT ham_status_t HAM_CALLCONV
    hola_count_if(ham_db_t *db, ham_txn_t *txn, hola_bool_predicate_t *pred,
            hola_result_t *result);
```

Same as `hola_count`, but only counts keys where the `pred` function (a structure which describes a callback function) returns true. In SQL this is similar to specifying a WHERE clause when COUNTing: SELECT COUNT(col) WHERE ...

```
    HAM_EXPORT ham_status_t HAM_CALLCONV
    hola_count_distinct_if(ham_db_t *db, ham_txn_t *txn, hola_bool_predicate_t *pred,
            hola_result_t *result);
```

Same as `hola_count_if`, but for distinct keys.

In addition to counting, there are a few other operations that are currently implemented:

```
    HAM_EXPORT ham_status_t HAM_CALLCONV
    hola_average(ham_db_t *db, ham_txn_t *txn, hola_result_t *result);
```

Calculates the average of all keys. Also exists as `hola_average_if` with a predicate.

```
    HAM_EXPORT ham_status_t HAM_CALLCONV
    hola_sum(ham_db_t *db, ham_txn_t *txn, hola_result_t *result);
```

Calculates the sum of all keys. Also exists as `hola_sum_if`.

These functions are just small examples of what is possible in a key-value store which is optimized for analytics. Which analytical functions are the most important for you?
