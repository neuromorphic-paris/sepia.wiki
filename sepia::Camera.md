In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::Camera` represents a generic event-based camera.

```cpp
namespace sepia {
    class Camera : public virtual Observable {
        public:
            Camera() : Observable() {}
    };
}
```

`sepia::SpecialisedCamera` represents a template-specialized generic event-based camera. It includes a polling mechanism.

```cpp
namespace sepia { 
    template <typename HandleEvent, typename HandleException>
    class SpecialisedCamera : public virtual Camera, public SpecialisedObservable<HandleEvent, HandleException>, public CircularFifo {
        public:
            SpecialisedCamera(
                HandleEvent handleEvent,
                HandleException handleException,
                std::size_t fifoSize = 1 << 24,
                std::chrono::milliseconds sleepDuration = std::chrono::milliseconds(10)
            );
    };
}
```

- The statement `handleEvent(event)`, where `event` is a `sepia::Event `, must be valid.
- The statement `handleException(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- `fifoSize` is the size of the circular FIFO held by the camera.
- `sleepDuration` is the idle time after an unsuccessful FIFO polling.