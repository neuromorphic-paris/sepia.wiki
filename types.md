In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

The different Event Stream types are represented by the `sepia::type` enumeration, defined as:
```cpp
namespace sepia {
    enum class type : uint8_t {
        generic = 0,
        dvs = 1,
        atis = 2,
        color = 4,
    };
}
```
The value associated with each type is the Event Stream type code.

The `sepia::header` structure contains the parameters stored in an Event Stream file header:
```cpp
namespace sepia {
    struct header {
        std::array<uint8_t, 3> version;
        type event_stream_type;
        uint16_t width;
        uint16_t height;
    };
```

The `sepia::dispatch` enumeration defines when events are dispatched by an observable. See [[observable]] for details.
```cpp
namespace sepia {
    enum class dispatch {
        synchronously_but_skip_offset,
        synchronously,
        as_fast_as_possible,
    };
}
```

Sepia defines the following event types:

```cpp
namespace sepia {

    /// generic_event represents the parameters of a generic event.
    struct generic_event {
        /// t represents the event's timestamp.
        uint64_t t;

        /// bytes stores the data payload associated with the event.
        std::vector<uint8_t> bytes;
    };

    /// dvs_event represents the parameters of a change detection.
    struct dvs_event {
        /// t represents the event's timestamp.
        uint64_t t;

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases from bottom to top.
        uint16_t y;

        /// is_increase is false if the light is decreasing.
        bool is_increase;
    };

    /// atis_event represents the parameters of a change detection or an exposure measurement.
    struct atis_event {
        /// t represents the event's timestamp.
        uint64_t t;

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases bottom to top.
        uint16_t y;

        /// is_threshold_crossing is false if the event is a change detection, and true if it is a threshold crossing.
        bool is_threshold_crossing;

        /// change detection: polarity is false if the light is decreasing.
        /// exposure measurement: polarity is false for a first threshold crossing.
        bool polarity;
    };

    /// color_event represents the parameters of a color event.
    struct color_event {
        /// t represents the event's timestamp.
        uint64_t t;

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases bottom to top.
        uint16_t y;

        /// r represents the red component of the color.
        uint8_t r;

        /// g represents the green component of the color.
        uint8_t g;

        /// b represents the blue component of the color.
        uint8_t b;
    };

    /// simple_event represents the parameters of a specialized DVS event.
    struct simple_event {
        /// t represents the event's timestamp.
        uint64_t t;

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases from bottom to top.
        uint16_t y;
    };

    /// threshold_crossing represents the parameters of a specialized ATIS event.
    struct threshold_crossing {
        /// t represents the event's timestamp.
        uint64_t t;

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases from bottom to top.
        uint16_t y;

        /// is_second is false if the event is a first threshold crossing.
        bool is_second;
    };
```

The event types associated with Event Stream types are actually templates of the `sepia::event` type, in order to generalize several functions. Therefore, the following types are equivalent:
- `sepia::generic_event` is identical to `sepia::event<sepia::type::generic>`
- `sepia::dvs_event` is identical to `sepia::event<sepia::type::dvs>`
- `sepia::atis_event` is identical to `sepia::event<sepia::type::atis>`
- `sepia::color_event` is identical to `sepia::event<sepia::type::color>`
