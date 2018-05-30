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


- `filename` is the target file path (absolute or relative to the compiled executable).
- The statement `handleEvent(atisEvent)`, where `atisEvent` is a `sepia::AtisEvent`, must be valid.
- The statement `handleException(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- The statement `mustRestart()` must be valid and return a boolean. If this boolean is `true`, the event reader rolls back to the file beginning and starts generating events again. Otherwise, the `sepia::EndOfFile` exception is thrown.
- `dispatch` specifies when the events are dispatched.
- `chunkSize` is the number of bytes in each read chunk. Bytes are grouped for reading to increase performance.
 