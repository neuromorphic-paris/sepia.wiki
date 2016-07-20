opalKellyAtisSepia::LogObservable is a simplified [[sepia::LogObservable]] constructor to use with the Opal Kelly Atis.
    
```cpp
namespace opalKellyAtisSepia {
    template <typename HandleEvent, typename HandleException>
    class LogObservable : public sepia::LogObservable<HandleEvent, HandleException, Expand> {
            LogObservable(
                HandleEvent handleEvent,
                HandleException handleException,
                std::string filename,
                bool slowDownToRealTime = false,
                std::function<bool()> mustRestart = []() -> bool {
                    return false;
                },
                Expand expand = Expand()
            );
    };
}
```


