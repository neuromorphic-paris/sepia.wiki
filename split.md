In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

`sepia::split` separates a stream of DVS or ATIS events into two streams of specialized events. The function has the following signature:

```cpp
namespace sepia {
    /// split separates a stream of DVS or ATIS events into specialized streams.
    template <type event_stream_type, typename HandleFirstSpecializedEvent, typename HandleSecondSpecializedEvent>
    class split;
}
``` 

The specialization for DVS events has the signature:
```cpp
namespace sepia {
    /// split separates a stream of DVS events into two streams of simple events.
    template <typename HandleIncreaseEvent, typename HandleDecreaseEvent>
    class split<type::dvs, HandleIncreaseEvent, HandleDecreaseEvent> {
        public:
        split<type::dvs, HandleIncreaseEvent, HandleDecreaseEvent>(
            HandleIncreaseEvent handle_increase_event,
            HandleDecreaseEvent handle_decrease_event);

        /// operator() handles an event.
        virtual void operator()(dvs_event dvs_event);
    };
}
```

- The expression `handle_increase_event(simple_event)`, where `simple_event` is a `sepia::simple_event` object, must be valid.
- The expression `handle_decrease_event(simple_event)`, where `simple_event` is a `sepia::simple_event` object, must be valid.

It is possible to create a `sepia::split<sepia::type::dvs>` from functors with `sepia::make_split<sepia::type::dvs>`:

```cpp
auto split = sepia::make_split<sepia::type::dvs>(
    [](sepia::simple_event simple_event) {
        // do something when an increase (ON) event happens
    },
    [](sepia::simple_event simple_event) {
        // do something when a decrease (OFF) event happens
    });
```

The specialization for ATIS events has the signature:
```cpp
namespace sepia {
    /// split separates a stream of ATIS events into two streams of DVS events and threshold crossing events.
    template <typename HandleDvsEvent, typename HandleThresholdCrossing>
    class split<type::atis, HandleDvsEvent, HandleThresholdCrossing> {
        public:
        split<type::atis, HandleDvsEvent, HandleThresholdCrossing>(
            HandleDvsEvent handle_dvs_event,
            HandleThresholdCrossing handle_threshold_crossing);

        /// operator() handles an event.
        virtual void operator()(atis_event atis_event);
    };
}
```

- The expression `handle_dvs_event(dvs_event)`, where `dvs_event` is a `sepia::dvs_event` object, must be valid.
- The expression `handle_threshold_crossing(threshold_crossing)`, where `threshold_crossing` is a `sepia::threshold_crossing` object, must be valid.

It is possible to create a `sepia::split<sepia::type::atis>` from functors with `sepia::make_split<sepia::type::atis>`:

```cpp
auto split = sepia::make_split<sepia::type::dvs>(
    [](sepia::dvs_event dvs_event) {
        // do something when a DVS event happens
    },
    [](sepia::threshold_crossing threshold_crossing) {
        // do something when a threshold crossing happens
    });
```