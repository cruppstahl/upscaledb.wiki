This tutorial demonstrates the use of hamsterdb Embedded Storage. It
will show how to create or open a Database, insert items, look them up
and delete them. It will also demonstrate the use of Database Cursors to
enumerate all items and to insert or delete items using Cursors. But
before hamsterdb can be used, it has to be configured, compiled and
installed. These steps are also described in this chapter.

hamsterdb Embedded Storage is written in ANSI-C and thus can be compiled
on nearly every available C compiler.

### Building for UNIX/POSIX systems

hamsterdb uses the GNU autotools for the build process, therefore
compiling and installing is as simple as it can get. After downloading
the sources, unpack them with the following command:

`$ tar -zxvf hamsterdb-v.v.v.tar.gz`

This command creates a subdirectory hamsterdb-v.v.v with all sources.
Change to this directory:

`$ cd hamsterdb-v.v.v`

Now run *./configure*, *make* and *make install* to build and install
the libraries and header files. Please note that you usually need root
privileges to install the header files and libraries. Also note that you
can change the compiler settings by adding flags to *./configure*; run
*./configure —help* for a list of all available options.

`$ ./configure`

`$ make`

Now change user to root:

`$ su`

`$ make install`

### Building for Microsoft Windows

The hamsterdb package includes Solution files for Microsoft Visual
Studio 2009. A free Express Edition with limited functionality can be
downloaded from Microsoft’s website. See
[http://msdn.microsoft.com/vstudio/express/visualc/download](http://msdn.microsoft.com/vstudio/express/visualc/download).

Additionally, you can download prebuilt libraries for Win32 from
[http://www.hamsterdb.com/download](http://www.hamsterdb.com/download).

To compile hamsterdb, unpack the hamsterdb sources and open the Solution
file in Visual Studio 2009. It can be found in the subdirectory *win32*.
It contains several projects: some examples, the dll project (to build a
dynamic library) and the lib project (to build a static library). Build
one (or both) of those projects to create your own hamsterdb library.
hamsterdb has several dependencies which you need for compilation
(BuildDependencies). You can download precompiled dependencies for Win32
on [http://hamsterdb.com](http://hamsterdb.com).

### Porting hamsterdb Embedded Storage to Other Platforms

Compiling hamsterdb without the provided autoconf or Visual Studio files
is easy. There are a few preprocessor macros which are mandatory, and
some others which are optional. They are described in the README file of
the hamsterdb source distribution.

If you want to port hamsterdb to another operating system or hardware
platform, you will most likely have to make some modifications. All
operating system-specific functions are declared in *src/os.h* and
defined in either **src/os*win32.cc*\_ or **src/os*posix.cc*\_. Please
get in touch with the author of hamsterdb to get help with these topics.
