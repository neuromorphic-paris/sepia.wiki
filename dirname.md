In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::dirname` is an implementation of UNIX's [dirname](https://en.wikipedia.org/wiki/Dirname). It has the following signature:
```cpp
namespace sepia {
    std::string dirname(const std::string& path);
}
```

- `filename` is the absolute path (or relative path to the current working directory) of the file to open for reading or writing.