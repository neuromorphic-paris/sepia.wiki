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
 
`sepia::make_observable<type>` has three optional parameters: `must_restart`, `dispatch` and `chunk_size`. 
- `must_restart` is called when the end of the stream is reached, and must return `true` if the stream is to be restarted from the top. It defaults to a function returning `false`. 
- `dispatch` specifies when the events are dispatched. Since the events' timestamps' time reference is the time the camera was switched on, if the recording started ten seconds after the initial timestamp, then the first event will be dispatched ten seconds after the playback started. Hence, `dispatch` provides three ways to handle time:
  - `sepia::dispatch::synchronously_but_skip_offset` (the default value) immediately dispatches the first event. The following events will be dispatched in real-time (waiting for the computer's clock).
  - `sepia::dispatch::synchronously` reads the events in real-time (waiting for the computer's clock). As an example, if the first event's timestamp is `1e6`, the observable will wait for one second before dispatching the first event.
  - `sepia::dispatch::as_fast_as_possible` dispatches the events as fast as possible. The only limit is the time it takes to handle an event.
- `chunk_size` sets the number of bytes read with each file access, and defaults to `1024`. The larger this value, the more memory is used. However, very small values tend to decrease performance.