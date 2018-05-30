In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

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