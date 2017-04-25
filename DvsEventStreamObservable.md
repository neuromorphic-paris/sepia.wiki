In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::DvsEventStreamObservable` is a template-specialised EventStreamObservable for DVS events.

```cpp
namespace sepia {

    /// DvsEventStreamObservable is a template-specialised EventStreamObservable for DVS events.
    template <typename HandleEvent, typename HandleException, typename MustRestart>
    class DvsEventStreamObservable : public EventStreamObservable {
        public:
            DvsEventStreamObservable(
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
- The statement `handleEvent(dvsEvent)`, where `dvsEvent` is a `sepia::DvsEvent`, must be valid.
- The statement `handleException(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- The statement `mustRestart()` must be valid and return a boolean. If this boolean is `true`, the event reader rolls back to the file beginning and starts generating events again. Otherwise, the `sepia::EndOfFile` exception is thrown.
- `dispatch` specifies when the events are dispatched.
- `chunkSize` is the number of bytes in each read chunk. Bytes are grouped for reading to increase performance.

`sepia::make_dvsEventStreamObservable` can be used to create an event stream observable from functors.

```cpp
auto dvsEventStreamObservable = sepia::make_dvsEventStreamObservable(
    "/Users/Bob/Desktop/recording.es",
    [](sepia::DvsEvent dvsEvent) {
        // do something with dvsEvent
    },
    [](std::exception_ptr exception) {
        // do something with exception
    }
);
```

`sepia::DvsEventStreamObservable` uses `sepia::HandleDvsByte` to decode bytes.

```cpp
namespace sepia {

    /// HandleDvsByte implements the event stream state machine for DVS events.
    class HandleDvsByte {
        public:
            HandleDvsByte();

            /// operator() handles a byte.
            virtual bool operator()(uint8_t byte, DvsEvent& dvsEvent);

            /// reset initialises the state machine.
            virtual void reset();
    };
}
```

- `byte` is a byte read from an Event Stream file.
- `dvsEvent` is a reference to the event to which the next decoded values should be written. `operator()` returns `true` if the byte completed the event.
