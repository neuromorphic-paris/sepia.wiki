In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

The function `sepia::event_stream_version` returns the Event Stream version supported by Sepia. It has the signature:

```cpp
namespace sepia {
    std::array<uint8_t, 3> event_stream_version();
}
```
The returned array contains the version's major, minor and patch numbers in that order.


`sepia::event_stream_signature` returns the magic number for Event Stream files:
```cpp
namespace sepia {
    std::string event_stream_signature();
}
```


