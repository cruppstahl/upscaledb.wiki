The C++ API

hamsterdb also provides a C++ wrapper class for C++ developers. To use
it, include *<ham/hamsterdb.hpp>*. All classes are in the namespace
`ham`:

    #include <ham/hamsterdb.hpp>
    using namespace ham;

Each C++ class and method usually wraps one single call to the C API.
Therefore, the C++ API is only documented if the behavior differs from
its C counterpart.

Currently, there are two samples using the C++ API: *samples/db6.cpp*
and *samples/env3.cpp*.
