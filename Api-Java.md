
### Status

The Java API is mostly up to date. The following functions are missing:

    - `hola_*`
    - `ham_db_get_parameters`
    - `ham_env_get_parameters`

### Installation

**Unixes, Linux, MacOS**  

Install all dependencies for the hamsterdb C API (see [[Api-C]]), then build
the hamsterdb C library. Afterwards, proceed as follows:

    cd hamsterdb-2.1.9/java
    make

This will build a native library (hamsterdb-java.so), and a jar file
(hamsterdb-2.1.9.jar).

**Microsoft Windows**  

Precompiled packages (DLLs, LIBs for 32bit and 64bit) are available for
downloading at http://hamsterdb.com/download.

The native java library is located in hamsterdb-win32-2.1.9/msvc2010/java_dll (or hamsterdb-win32-2.1.9/msvc2010/java_dll).

Then download the hamsterdb sources, and either build the jar file with your
favourite Java IDE or with a batch file:

    cd hamsterdb-2.1.9/java/java
    win32.bat

### Documentation

The Java API is documented with the standard java documentation syntax.
In most cases, the documentation is just a stub. It is recommended to refer to
the native documentation instead (http://files.hamsterdb.com/scripts/html_www/index.html).

### Samples

The source package includes a range of unittests which demonstrate the 
usage: http://github.com/cruppstahl/hamsterdb/java/unittests.

