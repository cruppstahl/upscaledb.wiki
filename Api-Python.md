
### Status

The Python API is mostly up to date. The following functions are missing:

    - `hola_*`
    - `ham_db_get_parameters`
    - `ham_env_get_parameters`

### Installation

Download the hamsterdb sources and build them as described here: [[Api-C]].
Then perform the following steps:

    cd hamsterdb-2.1.9/python
    make

### Documentation

The Python API is modelled closely after the C API. Please refer to 
the C documentation (http://files.hamsterdb.com/scripts/html_www/index.html).

### Samples

The Python sources include a sample:

  - https://github.com/cruppstahl/hamsterdb/blob/master/python/samples/db1.py

