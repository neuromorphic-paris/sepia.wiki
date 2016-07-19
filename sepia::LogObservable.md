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


