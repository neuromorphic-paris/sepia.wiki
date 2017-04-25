In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::EventStreamObservable` is a base class for event stream observables.

```cpp
namespace sepia {

    /// EventStreamObservable is a base class for event stream observables.
    class EventStreamObservable {
        public:

            /// Dispatch specifies when the events are dispatched.
            enum class Dispatch {
                synchronouslyButSkipOffset,
                synchronously,
                asFastAsPossible,
            };
    };
}
```

`sepia::EventStreamObservable::Dispatch` specifies when the events are dispatched:
  - `synchronouslyAButSkipOffset` will immediately dispatch the first event. The following events will be dispatched in real-time (waiting for the computer's clock) relatively to the first event.
  - `synchronously` will read the events in real-time (waiting for the computer's clock). As an example, if the first event's timestamp is `1e6`, the log observable will wait for one second before dispatching the first event.
  - `asFastAsPossible` will dispatch the events as fast as possible. The only limit is the time it takes to handle an event.
