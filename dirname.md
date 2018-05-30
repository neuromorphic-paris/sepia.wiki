In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

`sepia::dirname` is an implementation of UNIX's [dirname](https://en.wikipedia.org/wiki/Dirname). It has the following signature:
```cpp
namespace sepia {
    std::string dirname(const std::string& path);
}
```

- `path` is the absolute path (or relative path to the current working directory) to crop.