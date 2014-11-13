If you did not specify a key type (with `HAM_PARAM_KEY_TYPE` in
`ham_env_create_db`) or you specified the default `HAM_TYPE_BINARY`
type, then hamsterdb treats your keys as byte arrays and sorts them in
ascending order with the standard \_*memcmp \_* function of the C/C++
runtime library.

If such a sort order is not feasible for your data, you can overwrite
the sort function. You have to select the key type `HAM_TYPE_CUSTOM`,
write a callback function and register this function with
`ham_db_set_compare_func`. Keep in mind that you have to do this
whenever you create and open a Database, since the comparison function
is not stored in the Database itself. Registering your comparison
function has to take place immediately after you created or opened the
Database, and before you search, insert or erase keys!

pre. typedef int (\*ham*compare*func\_t)(ham*db*t **db,\
 const ham*u8*t**lhs, ham*size*t \*lhs*length,\
 const ham*u8*t **rhs, ham*size*t**rhs*length);

[API reference of
ham*db*set*compare*func](http://hamsterdb.com/public/scripts/html_www/group__ham__database.html#ga0fa5d7a6c42e161d07075cbfa157834d)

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

pre. \#include <stdio.h> // for printf\
\#include <stdlib.h> // for exit\
\#include <ham/hamsterdb.h>\
static int\
my*int*compare (ham*db*t **db, ham*u8*t**lhs, ham*size*t lhs*size,\
 ham*u8*t \*rhs, ham*size*t rhs*size)\
{\
 int nlhs = **lhs;\
 int nrhs =**(int **)rhs;\
 if return –1;\
 if return +1;\
 return 0;\
}\
.\
int main \
{\
 ham*status*t st;\
 ham*db*t**db;\
 ham*parameter*t params[] = {\
 {HAM*PARAM*KEY*TYPE, HAM*TYPE*CUSTOM},\
 \
 };\
 //\
 // … create or open the Environment and the Database\
 // don’t forget to call ham*env*create*db with the parameter list as
created above!\
 //\
 if ((st = ham*db*set*compare*func (db, my*int*compare)) != HAM*SUCCESS)
{\
 printf \\n", st, ham*strerror (st));\
 exit (–1);\
 }\
 // …\
}
