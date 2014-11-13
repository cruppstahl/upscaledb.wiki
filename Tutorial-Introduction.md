What is hamsterdb Embedded Storage?
-----------------------------------

hamsterdb Embedded Storage (“hamsterdb”) is a lightweight embedded
database engine. Being “lightweight” describes the strengths and the
limitations of hamsterdb. It is very fast, but only supports a few
operations. It is embedded, and therefore does not have external
dependencies as an SQL server. It is simply a database engine, but not a
database management system (DBMS) and it has no relational functions or
other features provided by SQL.

Material Covered
----------------

This document applies to hamsterdb Embedded Storage version 2.1.\*. The
author will update the tutorial whenever the API changes. However, the
hamsterdb Embedded Storage API is very stable and so this tutorial
should also apply to future versions of hamsterdb Embedded Storage.

Conventions Used in this Tutorial
---------------------------------

In this text, a variety of conventions are used to explain the material.
Certain typographical and display elements are used for this purpose.

Any C/C++ code that is included directly in the text is displayed as:
`int i = 5`.

Any operating system commands discussed in the text are displayed as:
*make install*.

Operating system files that are discussed directly in the text are
displayed as: *file.txt*.

When a technical term of particular importance is first introduced and
discussed, it appears in bold font, as: **an important term**.

Although the programming examples and declarations usually are C code,
the author sometimes uses the C++ comment operator // as an
abbreviation.

Source code snippets are printed in a non-proportional font:

    int
    main (int argc, char **argv) {
      return printf (“hello world\n”);
    }

Please keep these standards in mind while reading this tutorial.

More Documentation on hamsterdb Embedded Storage
------------------------------------------------

This tutorial is just an add-on to the official API documentation. This
API documentation is available for reading online at
[http://www.hamsterdb.com/documentation](http://www.hamsterdb.com/documentation).
Unlike this tutorial, it covers the API in full detail. The API
documentation was generated with Doxygen, a source code documentation
tool. It is based on the header file
[hamsterdb.h](http://hamsterdb.com/public/scripts/html_www/hamsterdb_8h.html),
part of the hamsterdb Embedded Storage source.

Obtaining the Most Recent Versions
----------------------------------

This tutorial is always under development. The most recent version of
this document, of the hamsterdb Embedded Storage library and the API
documentation can be found at
[http://www.hamsterdb.com](http://www.hamsterdb.com).

hamsterdb Embedded Storage Licensing
------------------------------------

hamsterdb Embedded Storage is an open source library licensed under the
Apache Public License (APL) 2.0. If you download the hamsterdb source
files, the APL licenses can be found in the file COPYING. The APL allows
usage of hamsterdb in open source and closed source (commercial)
applications, practically without limitations. Older versions of
hamsterdb were released under GPL 2.0/GPL 3.0, which was more
restrictive.
