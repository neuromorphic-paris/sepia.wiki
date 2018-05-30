In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp)

`sepia::write_header` writes the header bytes to a byte stream.
```cpp
namespace sepia {
    template <type event_stream_type>
    void write_header(std::ostream& event_stream, uint16_t width, uint16_t height);
}
```
The `width` and `height` arguments can be omitted if `event_stream_type` is `sepia::type::generic`. 
