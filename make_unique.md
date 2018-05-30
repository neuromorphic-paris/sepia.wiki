In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

`make_unique` is a c++14 feature, quite useful to create `std::unique_ptr` of any kind without code duplication and explicit `new` use.

Since the Sepia library is c++11 compatible, it implements its own `make_unique`.

[This page](http://en.cppreference.com/w/cpp/memory/unique_ptr/make_unique) gives details on `std::make_unique`. Sepia's `make_unique` is identical, but lies in the namespace `sepia` instead of `std`.