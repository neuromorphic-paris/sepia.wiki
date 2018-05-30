In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

`sepia::write_header` writes the header bytes to a byte stream.
```cpp
namespace sepia {
    template <type event_stream_type>
    void write_header(std::ostream& event_stream, uint16_t width, uint16_t height);
}
```
- `event_stream` is the byte stream to write to.
- `width` is used to specify the width in the Event Stream header. It must one more than the largest x coordinate in the stream. It is ignored if `event_stream_type` is `sepia::type::generic`.
- `height` is used to specify the height in the Event Stream header. It must one more than the largest y coordinate in the stream. It is ignored if `event_stream_type` is `sepia::type::generic`.

The `width` and `height` arguments can be omitted if `event_stream_type` is `sepia::type::generic`. 