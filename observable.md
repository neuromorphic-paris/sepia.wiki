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

- `event_stream` is a stream containing the raw bytes to decode. The function `sepia::filename_to_ifstream` can be used to create such a stream from a path.
- the statement `handle_event(event)`, where `event` is a `sepia::event<event_stream_type>`, must be valid.
- the statement `handle_exception(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- the statement `must_restart()` must be valid and return a boolean. If this boolean is `true`, the event reader rolls back to the file beginning and starts generating events again. Otherwise, the `sepia::end_of_file` exception is passed to `handle_exception` as a `std::exception_ptr`.
- `dispatch` specifies when the events are dispatched. It selects one of three ways to handle time:
  - `sepia::dispatch::synchronously_but_skip_offset` immediately dispatches the first event in the steam. The following events will be dispatched in real-time (waiting for the computer's clock) relatively to the first event.
  - `sepia::dispatch::synchronously` reads the events in real-time (waiting for the computer's clock). As an example, if the first event's timestamp is `1e6`, the observable will wait for one second before dispatching the first event.
  - `sepia::dispatch::as_fast_as_possible` dispatches the events as fast as possible. The only limit is the time it takes to handle an event.
- `chunk_size` is the number of bytes in each read chunk. Bytes are grouped for reading to increase performance.

`sepia::make_observable` can be used to create an observable from functors:
```cpp
namespace sepia {
    template <
        type event_stream_type,
        typename HandleEvent,
        typename HandleException,
        typename MustRestart = decltype(&false_function)>
    std::unique_ptr<observable<event_stream_type, HandleEvent, HandleException, MustRestart>> make_observable(
        std::unique_ptr<std::istream> event_stream,
        HandleEvent handle_event,
        HandleException handle_exception,
        MustRestart must_restart = &false_function,
        dispatch dispatch_events = dispatch::synchronously_but_skip_offset,
        std::size_t chunk_size = 1 << 10);
}
```

As an example, to create an DVS observable from file */path/to/dvs.es*, one can write:
```cpp
auto observable = sepia::make_observable<sepia::type::dvs>(
    sepia::filename_to_ifstream("/path/to/dvs.es"),
    [](sepia::dvs_event dvs_event) {
        // handle DVS event when they happen
    },
    [](std::exception_ptr exception) {
        // handle exceptions
    });
```

The observable reads and dispatches events using a dedicated thread. `sepia::make_observable` returns almost immediately. To block until the end of the stream is reached, one can use the `sepia::join_observable` function:
```cpp
namespace sepia {
    template <type event_stream_type, typename HandleEvent>
    void join_observable(
        std::unique_ptr<std::istream> event_stream,
        HandleEvent handle_event,
        std::size_t chunk_size = 1 << 10);
}
```

As an example, events from a file can be loaded in memory with the following code:
```cpp
std::vector<sepia::dvs_event> events;
sepia::join(
    sepia::filename_to_ifstream("/path/to/dvs.es"),
    [&](sepia::dvs_event dvs_event) {
        events.push_back(dvs_event);
    });
// events is now filled with the events from /path/to/dvs.es
```

Internally, `sepia::observable` uses the `sepia::handle_byte` function, which implements the state machine associated with each event type. It has a signature equivalent to:
```cpp
namespace sepia {
    template <type event_stream_type>
    class handle_byte {
        handle_byte();
        
        /// operator() handles a byte.
        virtual bool operator()(uint8_t byte, event<event_stream_type>& event);

        /// reset initializes the state machine.
        virtual void reset();
    };
}
```

- `byte` is the next byte to handle from the raw stream.
- `event` is managed by the calling function, but its fields are set by `handle_byte::operator()`. If the given byte completes an event, the function returns `true`: the event is ready for dispatching.

`sepia::join_observable` uses the `sepia::capture_exception` class internally to selectively re-throw exception pointers. This class has the signature:

```cpp
namespace sepia {
    class capture_exception {
        public:
        capture_exception() = default;

        /// operator() handles an exception.
        virtual void operator()(std::exception_ptr exception)

        /// wait blocks until the held exception is set.
        virtual void wait();

        /// rethrow_unless raises the internally held exception unless it matches one of the given types.
        template <typename... Exceptions>
        void rethrow_unless();
    };
}
```
