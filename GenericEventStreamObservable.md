In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::GenericEventStreamObservable` is a template-specialised EventStreamObservable for generic events.

```cpp
namespace sepia {

    /// GenericEventStreamObservable is a template-specialised EventStreamObservable for generic events.
    template <typename HandleEvent, typename HandleException, typename MustRestart>
    class GenericEventStreamObservable : public EventStreamObservable {
        public:
            GenericEventStreamObservable(
                const std::string& filename,
                HandleEvent handleEvent,
                HandleException handleException,
                MustRestart mustRestart,
                EventStreamObservable::Dispatch dispatch,
                const std::size_t& chunkSize
            );
    };
}
```

- `filename` is the target file path (absolute or relative to the compiled executable).
- The statement `handleEvent(genericEvent)`, where `genericEvent` is a `sepia::GenericEvent`, must be valid.
- The statement `handleException(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- The statement `mustRestart()` must be valid and return a boolean. If this boolean is `true`, the event reader rolls back to the file beginning and starts generating events again. Otherwise, the `sepia::EndOfFile` exception is thrown.
- `dispatch` specifies when the events are dispatched.
- `chunkSize` is the number of bytes in each read chunk. Bytes are grouped for reading to increase performance.

`sepia::make_genericEventStreamObservable` can be used to create an event stream observable from functors.

```cpp
auto genericEventStreamObservable = sepia::make_genericEventStreamObservable(
    "/Users/Bob/Desktop/recording.es",
    [](sepia::GenericEvent genericEvent) {
        // do something with genericEvent
    },
    [](std::exception_ptr exception) {
        // do something with exception
    }
);
```