In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

Sepia defines three structures:

```cpp
namespace sepia {

    /// Event represents the parameters of a change detection or an exposure measurement.
    struct Event {

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases bottom to top.
        uint16_t y;

        /// timestamp represents the event's timestamp.
        int64_t timestamp;

        /// isThresholdCrossing is false if the event is a change detection, and true if it is a threshold crossing.
        bool isThresholdCrossing;

        /// change detection: polarity is false if the light is decreasing.
        /// exposure measurement: polarity is false for a first threshold crossing.
        bool polarity;
    };
}
```

```cpp
namespace sepia {

    /// ChangeDetection represents the parameters of a change detection.
    struct ChangeDetection {

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases from bottom to top.
        uint16_t y;

        /// timestamp represents the event's timestamp.
        int64_t timestamp;

        /// isIncrease is false if the light is decreasing.
        bool isIncrease;
    };
}
```

```cpp
namespace sepia {

    /// ThresholdCrossing represent the parameters of a threshold crossing.
    struct ThresholdCrossing {

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases from bottom to top.
        uint16_t y;

        /// timestamp represents the event's timestamp.
        int64_t timestamp;

        /// isSecond is false if the event is a first threshold crossing.
        bool isSecond;
    };
}

```cpp
namespace sepia {

    /// ColorEvent represents the parameters of a color event.
    struct ColorEvent {

        /// x represents the coordinate of the event on the sensor grid alongside the horizontal axis.
        /// x is 0 on the left, and increases from left to right.
        uint16_t x;

        /// y represents the coordinate of the event on the sensor grid alongside the vertical axis.
        /// y is 0 on the bottom, and increases bottom to top.
        uint16_t y;

        /// timestamp represents the event's timestamp.
        uint64_t timestamp;

        /// r represents the red component of the color.
        uint8_t r;

        /// g represents the green component of the color.
        uint8_t g;

        /// b represents the blue component of the color.
        uint8_t b;
    };
}
