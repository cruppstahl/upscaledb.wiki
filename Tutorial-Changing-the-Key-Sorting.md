If you did not specify a key type (with `HAM_PARAM_KEY_TYPE` in
`ham_env_create_db`) or you specified the default `HAM_TYPE_BINARY`
type, then hamsterdb treats your keys as byte arrays and sorts them in
ascending order with the standard `memcmp()` function of the C/C++
runtime library.

If such a sort order is not feasible for your data, you can overwrite
the sort function. You have to select the key type `HAM_TYPE_CUSTOM`,
write a callback function and register this function with
`ham_db_set_compare_func`. Keep in mind that you have to do this
whenever you create and open a Database, since the comparison function
is not stored in the Database itself. Registering your comparison
function has to take place immediately after you created or opened the
Database, and before you search, insert or erase keys!

    typedef int (*ham_compare_func_t)(ham_db_t **db,
            const ham_u8_t *lhs, ham_size_t *lhs_length,
            const ham_u8_t *rhs, ham_size_t *rhs_length);

[API reference of
ham_db_set_compare_func](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#ga0fa5d7a6c42e161d07075cbfa157834d)

The callback function receives four parameters: the “left-hand side” and
the “right-hand side” of the compare operation. It returns –1 if the
left-hand side is smaller than the right-hand side, it returns 0 if both
keys are equal, or +1 if right-hand side is smaller than left-hand side.

The following code snippet casts the keys to integer values and compares
those integers. Please note that the layout of integers in memory is
endian-dependent. If you copy your Database from an Intel PC to an IBM
PowerPC system, you will encounter strange behaviour, because the
sorting will fail. To be on the safe side, you should always explicitly
set the endianness of your data, i.e. by using `ntohs` or similar
functions provided by your environment (you can also use the hamsterdb
endian macros defined in *src/endianswap.h*.) In this example, the
endianness of the data is ignored.

    #include <stdio.h> // for printf
    #include <stdlib.h> // for exit
    #include <ham/hamsterdb.h>
    static int
    my_int_compare (ham_db_t *db, ham_u8_t *lhs, ham_size_t lhs_size,
                    ham_u8_t *rhs, ham_size_t rhs_size) {
      int nlhs = *lhs;
      int nrhs = *(int *)rhs;
      if (nlhs < nrhs) return –1;
      if (nlhs > nrhs) return +1;
      return 0;
    }

    int main()
    {
      ham_status_t st;
      ham_db_t *db;
      ham_parameter_t params[] = {
        {HAM_PARAM_KEY_TYPE, HAM_TYPE_CUSTOM},
        {0, 0}
      };
      //
      // … create or open the Environment and the Database
      // don’t forget to call ham_env_create_db with the parameter list as
      // created above!
      //
      if ((st = ham_db_set_compare_func (db, my_int_compare)) != HAM_SUCCESS) {
        printf ("error %d: %s\n", st, ham_strerror(st));
        exit (–1);
      }
      // …
    }
