In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

The `sepia::header` structure contains the parameters stored in an Event Stream file header:
```cpp
namespace sepia {
    struct header {
        /// version contains the version's major, minor and patch numbers in that order.
        std::array<uint8_t, 3> version;

        /// event_stream_type is the type of the events in the associated stream.
        type event_stream_type;

        /// width is at least one more than the largest x coordinate among the stream's events.
        uint16_t width;

        /// heaight is at least one more than the largest y coordinate among the stream's events.
        uint16_t height;
    };
}
```