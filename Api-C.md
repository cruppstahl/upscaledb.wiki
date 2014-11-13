
### Status

This is the main API and always up-to-date.

### Installation

**Unixes, Linux**  

Download the sources from http://hamsterdb.com/download. Then proceed as follows(this assumes that the current version is 2.1.9; adjust as needed):

    tar -zxvf hamsterdb-2.1.9.tar.gz
    cd hamsterdb-2.1.9
    ./configure
    make
    sudo make install

A few dependencies are required, some of them are optional. Here are the
package names for Debian/Ubuntu:

    libdb-dev (optional)
    protobuf-compiler (optional)
    libprotobuf-dev (optional)
    libgoogle-perftools-dev (recommended)
    libboost-system-dev
    libboost-thread-dev
    libboost-dev

For building the (optional) remote server, libuv is required. It needs to be
installed from source; the files are available at
https://github.com/joyent/libuv.

**MacOS**  

The MacOS installation can be managed through homebrew
(http://brewformulas.org/Hamsterdb).

    brew install hamsterdb

**Microsoft Windows**  

Precompiled packages (DLLs, LIBs for 32bit and 64bit) are available for
download at http://hamsterdb.com/download.

To compile hamsterdb from scratch, project files for Microsoft Visual Studio
2010 and 2013 are supplied. The precompiled dependencies are also available 
at http://github.com/cruppstahl/hamsterdb-alien.

### Documentation

The API documentation is built with Doxygen. It can be viewed online
(http://files.hamsterdb.com/scripts/html_www/index.html).

For generating the documentation, follow these steps (make sure that Doxygen
is installed):

    cd hamsterdb-2.1.9
    make doc

The generated html files are part of the Win32 download page.

### Samples

The source package comes with a variety of samples, they can be viewed online: 

  - http://hamsterdb.com/documentation/samples/
  - http://github.com/cruppstahl/hamsterdb/samples

