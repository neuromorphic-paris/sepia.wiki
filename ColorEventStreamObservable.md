In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::ColorEventStreamObservable` is a template-specialised EventStreamObservable for color events.

```cpp
namespace sepia {

    /// ColorEventStreamObservable is a template-specialised EventStreamObservable for color events.
    template <typename HandleEvent, typename HandleException, typename MustRestart>
    class ColorEventStreamObservable : public EventStreamObservable {
        public:
            ColorEventStreamObservable(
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
- The statement `handleEvent(colorEvent)`, where `colorEvent` is a `sepia::ColorEvent`, must be valid.
- The statement `handleException(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- The statement `mustRestart()` must be valid and return a boolean. If this boolean is `true`, the event reader rolls back to the file beginning and starts generating events again. Otherwise, the `sepia::EndOfFile` exception is thrown.
- `dispatch` specifies when the events are dispatched.
- `chunkSize` is the number of bytes in each read chunk. Bytes are grouped for reading to increase performance.

`sepia::make_colorEventStreamObservable` can be used to create an event stream observable from functors.

```cpp
auto colorEventStreamObservable = sepia::make_colorEventStreamObservable(
    "/Users/Bob/Desktop/recording.es",
    [](sepia::ColorEvent colorEvent) {
        // do something with colorEvent
    },
    [](std::exception_ptr exception) {
        // do something with exception
    }
);
```

`sepia::DvsEventStreamObservable` uses `sepia::HandleColorByte` to decode bytes.

```cpp
namespace sepia {

    /// HandleColorByte implements the event stream state machine for DVS events.
    class HandleColorByte {
        public:
            HandleColorByte();

            /// operator() handles a byte.
            virtual bool operator()(uint8_t byte, ColorEvent& colorEvent);

            /// reset initialises the state machine.
            virtual void reset();
    };
}
```

- `byte` is a byte read from an Event Stream file.
- `colorEvent` is a reference to the event to which the next decoded values should be written. `operator()` returns `true` if the byte completed the event.
