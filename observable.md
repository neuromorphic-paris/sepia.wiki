In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::observable` reads bytes from a stream and dispatches events. It is specialized for each event type supported by Sepia:

```cpp
namespace sepia {
    template <type event_stream_type, typename HandleEvent, typename HandleException, typename MustRestart>
    class observable {
        public:
        observable(
            std::unique_ptr<std::istream> event_stream,
            HandleEvent handle_event,
            HandleException handle_exception,
            MustRestart must_restart,
            dispatch dispatch_events,
            std::size_t chunk_size);
    };
}
```

- 