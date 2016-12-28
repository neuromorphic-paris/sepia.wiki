In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::SpecialisedCamera` is an abstract event-based camera. It implements a thread-safe circular FIFO, and starts a thread during construction for dispatching events stored in the FIFO. Actual cameras must inherit `sepia::Camera` and start a second thread at construction for polling the camera and filling the FIFO.

```cpp
namespace sepia {

    /// SpecialisedCamera represents a template-specialised generic event-based camera.
    template <typename EventType, typename HandleEvent, typename HandleException>
    class SpecialisedCamera {
        public:
            SpecialisedCamera(
                HandleEvent handleEvent,
                HandleException handleException,
                std::size_t fifoSize,
                std::chrono::milliseconds sleepDuration
           );
    };
}
```

- The statement `handleEvent(event)`, where `event` has the type `EventType`, must be valid.
- The statement `handleException(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- `fifoSize` is the size of the circular FIFO.
- `sleepDuration` is the idle time after an unsuccessful FIFO polling.
