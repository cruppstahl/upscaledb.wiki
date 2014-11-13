
### Status

The Erlang API is mostly up to date. The following functions are missing:

    - `hola_*`
    - `ham_db_get_parameters`
    - `ham_env_get_parameters`

### Installation

Fetch the sources from the hamsterdb erlang repository:

    git clone https://github.com/cruppstahl/hamsterdb-erlang.git
    cd hamsterdb-erlang
    make

### Documentation

The Erlang API is documented with the standard erlang documentation syntax.
In most cases, the documentation is just a stub. It is recommended to refer to
the native documentation instead (http://files.hamsterdb.com/scripts/html_www/index.html).

### Samples

The erlang package includes a test which also serves as sample:

  - https://github.com/cruppstahl/hamsterdb-erlang/blob/master/src/ham_tests.erl

