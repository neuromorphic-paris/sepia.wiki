In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

Several Sepia functions expect a stream as parameter. The functions `sepia::filename_to_ifstream` and `sepia::filename_to_ofstream` can be used to open a file for reading or writing, and check the stream's validity:
```cpp
namespace sepia {
    std::unique_ptr<std::ifstream> filename_to_ifstream(const std::string& filename);
    std::unique_ptr<std::ofstream> filename_to_ofstream(const std::string& filename);
}
```
- `filename` is the absolute path (or relative path to the current working directory) of the file to open for reading or writing.