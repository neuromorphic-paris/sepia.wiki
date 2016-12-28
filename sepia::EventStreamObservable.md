In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::EventStreamObservable` dispatches events from an event stream file.

```cpp
namespace sepia {

    /// EventStreamObservable dispatches events from an event stream file.
    class EventStreamObservable {
        public:

            /// Dispatch specifies when the events are dispatched.
            enum class Dispatch {
                synchronouslyAndSkipOffset,
                synchronously,
                asFastAsPossible,
            };
    };
}
```

`sepia::EventStreamObservable::Dispatch` specifies when the events are dispatched:
  - `synchronouslyAndSkipOffset` will immediately dispatch the first event. The following events will be dispatched in real-time (waiting for the computer's clock).
  - `synchronously` will read the events in real-time (waiting for the computer's clock). As an example, if the first event's timestamp is `1e6`, the log observable will wait for one second before dispatching the first event.
  - `asFastAsPossible` will dispatch the events as fast as possible. The only limit is the time it takes to handle an event.

`sepia::SpecialisedEventStreamObservable` is a template-specialized event stream observable.

```cpp
namespace sepia {

    /// SpecialisedEventStreamObservable represents a template-specialised Event Stream observable.
    template <typename HandleEvent, typename HandleException>
    class SpecialisedEventStreamObservable : public EventStreamObservable {
        public:
            SpecialisedEventStreamObservable(
                HandleEvent handleEvent,
                HandleException handleException,
                std::string filename,
                EventStreamObservable::Dispatch dispatch,
                std::function<bool()> mustRestart,
                std::size_t chunkSize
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

`sepia::make_eventStreamObservable` creates an event stream observable from functors.

    /// make_eventStreamObservable creates an event stream observable from functors.
    template<typename HandleEvent, typename HandleException>
    std::unique_ptr<SpecialisedEventStreamObservable<HandleEvent, HandleException>> make_eventStreamObservable(
        HandleEvent handleEvent,
        HandleException handleException,
        std::string filename,
        EventStreamObservable::Dispatch dispatch = EventStreamObservable::Dispatch::synchronouslyAndSkipOffset,
        std::function<bool()> mustRestart = []() -> bool {
            return false;
        },
        std::size_t chunkSize = 1 << 10
    )
