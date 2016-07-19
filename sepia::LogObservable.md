`sepia::LogObservable` reads and decodes events from a file.

```cpp
namespace sepia {
    template <typename HandleEvent, typename HandleException, typename Expand>
    class LogObservable : public SpecialisedObservable<HandleEvent, HandleException> {
        public:
            LogObservable(
                HandleEvent handleEvent,
                HandleException handleException,
                std::string filename,
                Expand expand,
                std::string signature,
                std::size_t eventLength,
                bool slowDownToRealTime = false,
                std::function<bool()> mustRestart = []() -> bool {
                    return false;
                }
    };
}
```

- The statement `handleEvent(sepia::Event event)`, where `handleEvent` is an `HandleEvent`, must be valid.
- The statement `handleException(std::exception_ptr exception)` must be valid.
