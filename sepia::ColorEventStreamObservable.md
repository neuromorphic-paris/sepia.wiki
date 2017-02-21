In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::SpecialisedColorEventStreamObservable` is a template-specialized event stream observable. It inherits `sepia::EventStreamObservable` (see [[sepia::EventStreamObservable]]).

```cpp
namespace sepia {

    /// SpecialisedColorEventStreamObservable represents a template-specialised Event Stream observable.
    template <typename HandleEvent, typename HandleException>
    class SpecialisedColorEventStreamObservable : public EventStreamObservable {
        public:
            SpecialisedColorEventStreamObservable(
                std::string filename,
                HandleEvent handleEvent,
                HandleException handleException,
                EventStreamObservable::Dispatch dispatch = EventStreamObservable::Dispatch::synchronouslyAndSkipOffset,
                std::function<bool()> mustRestart = []() -> bool {
                    return false;
                },
                std::size_t chunkSize = 1 << 10
            );
    };
}
```

- The statement `handleEvent(event)`, where `event` is a `sepia::Event`, must be valid.
- The statement `handleException(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- `filename` is the target file path (absolute or relative to the compiled executable).
- `dispatch` specifies when the events are dispatched.
- `mustRestart` is a function called when the end of the file is reached. If this function returns `true`, the event reader rolls back to the file beginning and starts generating events again. `expand` is reset. Otherwise, the `EndOfFile` exception is thrown.
- `chunkSize` is the number of bytes in each read chunk. Bytes are grouped for reading to increase performance.

`sepia::make_colorEventStreamObservable` can be used to create an event stream observable from functors.

```cpp
auto colorEventStreamObservable = sepia::make_colorEventStreamObservable(
    "/Users/Bob/Desktop/recording.es",
    [](sepia::ColorEvent event) {
        // do something with event
    },
    [](std::exception_ptr exception) {
        // do something with exception
    }
);
```