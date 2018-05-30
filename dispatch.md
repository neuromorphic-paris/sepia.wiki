In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp)

The sepia::dispatch enumeration defines when events are dispatched by an observable. See [[observable]] for details.

```cpp
namespace sepia {
    enum class dispatch {
        synchronously_but_skip_offset,
        synchronously,
        as_fast_as_possible,
    };
}
```