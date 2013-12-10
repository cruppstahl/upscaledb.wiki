Unlike the C/C++ API, wrapper APIs do not necessarily require access to the full functionality. Also, the actual design of a wrapper API strongly depends on the target language and its usage patterns. Therefore, supported APIs only encapsulate low-level functions. High-level functions have to be provided by other layers.

APIs have different scopes:
   1. stage 1 is basic non-transactional K/V functionality.
   2. Transaction support
   3. cursor support

## API scope

Stage 1:
   - Environment: create, open, close, rename_db, erase_db, flush
   - Database: create, open, close, insert, find, erase

Stage 2:
   - Transaction: begin, abort, commit

Stage 3:
   - Cursor: begin, insert, find, erase, move, close

Not supported:
   - Approx. matching
   - Partial reads/writes
   - ham_db_get_parameters, ham_env_get_parameters
   - Encryption

### Java (Stage 3)
   - review implementation; could crash b/c HAM_AUTO_CLEANUP

### .NET (Stage 3)
   - review implementation; could crash b/c HAM_AUTO_CLEANUP

### Erlang (Stage 1)

### Python (Stage 1)
Use boost::python

### R (Stage 1)
See http://cran.r-project.org/web/packages/RBerkeley/

### Node.js (Stage 1)

