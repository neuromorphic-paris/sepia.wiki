`sepia::SpecialisedEventStreamObservable` is a template-specialized event stream observable.

```cpp
namespace sepia {

    /// SpecialisedEventStreamObservable represents a template-specialised Event Stream observable.
    template <typename HandleEvent, typename HandleException>
    class SpecialisedEventStreamObservable : public EventStreamObservable {
        public:
            SpecialisedEventStreamObservable(
                const std::string& filename,
                HandleEvent handleEvent,
                HandleException handleException,
                EventStreamObservable::Dispatch dispatch = EventStreamObservable::Dispatch::synchronouslyButSkipOffset,
                std::function<bool()> mustRestart = falseFunction,
                const std::size_t& chunkSize = 1 << 10
            );
    };
}
```

- `filename` is the target file path (absolute or relative to the compiled executable).
- The statement `handleEvent(event)`, where `event` is a `sepia::Event`, must be valid.
- The statement `handleException(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- `dispatch` specifies when the events are dispatched.
- `mustRestart` is a function called when the end of the file is reached. If this function returns `true`, the event reader rolls back to the file beginning and starts generating events again. Otherwise, the `EndOfFile` exception is thrown.
- `chunkSize` is the number of bytes in each read chunk. Bytes are grouped for reading to increase performance.

`sepia::make_eventStreamObservable` can be used to create an event stream observable from functors.

```cpp
auto eventStreamObservable = sepia::make_eventStreamObservable(
    "/Users/Bob/Desktop/recording.es",
    [](sepia::Event event) {
        // do something with event
    },
    [](std::exception_ptr exception) {
        // do something with exception
    }
);
```