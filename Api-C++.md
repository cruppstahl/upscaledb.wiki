
### Status

The C++ API is part of the native C library and always up to date. A few
functions (`hola_*`) are not wrapped in C++ classes, but can be used through
their C functions instead.

The C++ API is the single header file `hamsterdb.hpp`.

### Installation

Please follow the [[Api-C]] instructions. You will find `hamsterdb.hpp` in the
same directory as the other include files of hamsterdb.

### Documentation

The API documentation is built with Doxygen. It can be viewed online
(http://files.hamsterdb.com/scripts/html_www/index.html).

For generating the documentation, follow these steps (make sure that Doxygen
is installed):

    cd hamsterdb-2.1.9
    make doc

The generated html files are part of the Win32 download page.

### Samples

The C++ API has the following samples:

  - http://files.hamsterdb.com/scripts/html_www/db6_8cpp_source.html
  - http://files.hamsterdb.com/scripts/html_www/env3_8cpp_source.html

