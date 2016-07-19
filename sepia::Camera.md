`sepia::Camera` represents a generic event-based camera.

```cpp
namespace sepia {
    class Camera : public virtual Observable {
        public:
            Camera() : Observable() {}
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
            )
    };
}
```