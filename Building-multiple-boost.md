# Building multiple `boost` libraries

Usually, the default install works out of the box. But what if you have multiple environments installed and wish to build hamsterdb on some or all of them?


## When using the Microsoft solutions

When you use the solutions provided with the hamster, you can find those in the `./win32/` directory, [repo view](https://github.com/cruppstahl/hamsterdb/tree/master/win32) where each supported Microsoft Visual Studio release has a separate subdirectory named after it. Using these should be trivial.


### The `boost` prerequisite

However, hamsterdb v2.x has a few dependencies, one of which is the [boost library](http://www.boost.org/).

The provided MSVC solutions have their compiler and linker configuration set up to expect boost to reside in the `./3rd_party/boost/` directory.

When you build boost yourself, and have multiple Microsoft development platforms installed on your machine, then the regular
```
  pushd 3rd_party\boost\
  b2
  popd
```
won't deliver for all, as by default boost will only build for the most modern one it supports and finds on your system.
To make it work for all Microsoft development platforms, you'll have to build boost for each of them, before you can successfully build (link) the hamsterdb, unit test and sample application projects provided with the hamster.

To force boost to build on all available Microsoft platforms, you must follow [their documentation](http://www.boost.org/doc/libs/1_51_0/more/getting_started/windows.html#or-simplified-build-from-source) and [configure the boost `bjam` tool](http://www.boost.org/boost-build2/doc/html/bbv2/reference/tools.html#bbv2.reference.tools.compiler.msvc): when, for example, you have MSVC2008, 2010 and 2012 installed and wish to compile the hamster in all three (e.g. when you are a developer working on hamsterdb itself), then you must edit the `user-config.jam` file located in the `./3rd_party/boost/tools/build/v2/` directory and replace
```
# Configure specific msvc version (searched for in standard locations and PATH).
#using msvc ;
```
with this snippet:
```
# Configure specific msvc version (searched for in standard locations and PATH).
using msvc : 9.0 ;
using msvc : 10.0 ;
using msvc : 11.0 ;
```
where version 9.0 represents MSVC2008, 10.0 ~ MSVC2010 and 11.0 ~ MSVC2012.


#### b2: to Install or Not to Install

When you build the boost binaries yourself (as I do), then the [boost documentation]() shows you can 'install' the boost produce, by default in the `C:\Boost\` directory tree.

The hamsterdb projects you have simply _built_ boost, but you _don't have to have it installed_, as the provided projects will look for the required binaries in the `.\3rd_party\boost\` directory. This means that to set up boost, all you need to do is follow their section 5.2, i.e.
```
pushd .\3rd_party\boost
.\bootstrap.bat
.\b2
popd
```
and that's it.




## When using gcc

TBD