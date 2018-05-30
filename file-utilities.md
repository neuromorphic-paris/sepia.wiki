In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

Sepia provides several utility functions to manipulate paths, and create streams from files.

`sepia::dirname` is an implementation of UNIX's [dirname](https://en.wikipedia.org/wiki/Dirname). It has the following signature:
```cpp
namespace sepia {
    std::string dirname(const std::string& path);
}
```

`sepia::join` concatenates several path components:
```cpp
namespace sepia {
    template <typename Iterator>
    std::string join(Iterator begin, Iterator end);
    std::string join(std::initializer_list<std::string> components);
}
```
- `begin` must point to the first path component in the range, and must dereference to a string.
- `end` must point after the last path component in the range.
- `components` lists the elements that must be concatenated.

Several Sepia functions expect a stream as parameter. The functions `sepia::filename_to_ifstream` and `sepia::filename_to_ofstream` can be used to open a file for reading or writing, and check the stream's validity:
```cpp
namespace sepia {
    std::unique_ptr<std::ifstream> filename_to_ifstream(const std::string& filename);
    std::unique_ptr<std::ofstream> filename_to_ofstream(const std::string& filename);
}
```
- `filename` is the absolute path (or relative path to the current working directory) of the file to open for reading or writing.
