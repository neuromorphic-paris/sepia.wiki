In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::AtisEventStreamObservable` is a template-specialised EventStreamObservable for ATIS events.

```cpp
namespace sepia {

    /// AtisEventStreamObservable is a template-specialised EventStreamObservable for ATIS events.
    template <typename HandleEvent, typename HandleException, typename MustRestart>
    class AtisEventStreamObservable : public EventStreamObservable {
        public:
            AtisEventStreamObservable(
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
- The statement `handleEvent(atisEvent)`, where `atisEvent` is a `sepia::AtisEvent`, must be valid.
- The statement `handleException(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- The statement `mustRestart()` must be valid and return a boolean. If this boolean is `true`, the event reader rolls back to the file beginning and starts generating events again. Otherwise, the `sepia::EndOfFile` exception is thrown.
- `dispatch` specifies when the events are dispatched.
- `chunkSize` is the number of bytes in each read chunk. Bytes are grouped for reading to increase performance.

`sepia::make_atisEventStreamObservable` can be used to create an event stream observable from functors.

```cpp
auto atisEventStreamObservable = sepia::make_atisEventStreamObservable(
    "/Users/Bob/Desktop/recording.es",
    [](sepia::AtisEvent atisEvent) {
        // do something with atisEvent
    },
    [](std::exception_ptr exception) {
        // do something with exception
    }
);
```

`sepia::AtisEventStreamObservable` uses `sepia::HandleAtisByte` to decode bytes.

```cpp
namespace sepia {

    /// HandleAtisByte implements the event stream state machine for ATIS events.
    class HandleAtisByte {
        public:
            HandleAtisByte();

            /// operator() handles a byte.
            virtual bool operator()(uint8_t byte, AtisEvent& atisEvent);

            /// reset initialises the state machine.
            virtual void reset();
    };
}
```

- `byte` is a byte read from an Event Stream file.
- `atisEvent` is a reference to the event to which the next decoded values should be written. `operator()` returns `true` if the byte completed the event.
