In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

`sepia::specialized_camera` represents a template-specialized generic event-based camera. It implements a thread-safe FIFO, which can be used to isolate the event handling thread and the camera polling thread.

```cpp
namespace sepia {
    template <typename Event, typename HandleEvent, typename HandleException>
    class specialized_camera {
        public:
        specialized_camera(
            HandleEvent handle_event,
            HandleException handle_exception,
            std::size_t fifo_size,
            const std::chrono::milliseconds& sleep_duration);

        /// push adds an event to the circular FIFO in a thread-safe manner, as long as one thread only is writting.
        /// If the event could not be inserted (FIFO full), false is returned.
        virtual bool push(Event event);
    };
}
```

- The expression `handle_event(event)`, where `event` is an `Event` object, must be valid.
- The expression `handle_exception(exception)`, where `exception` is a `std::exception_ptr` object, must be valid.
- `fifo_size` is the maximum number of events in the thread-safe FIFO. If `push` is called while the FIFO is full, `false` is returned.
- `sleep_duration` is the time the event handling thread spends waiting after trying to read from an empty FIFO.