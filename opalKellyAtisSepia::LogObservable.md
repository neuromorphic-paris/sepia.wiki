In header [&lt;opalKellyAtisSepia.hpp&gt;](../blob/master/source/opalKellyAtisSepia.hpp).

`opalKellyAtisSepia::LogObservable` is a simplified [[sepia::LogObservable]] constructor to use with the Opal Kelly Atis.
    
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

- The statement `handleEvent(sepia::Event event)`, where `handleEvent` is an `HandleEvent`, must be valid.
- The statement `handleException(std::exception_ptr exception)` must be valid.
- `filename` is the target file path (absolute or relative to the compiled executable).
- `slowDownToRealTime`, if `true`, uses an internal clock to prevent events from being generated before their timestamp. Events are read as fast as possible otherwise.
- `mustRestart` is a function called when the end of the file is reached. If this function returns `true`, the event reader rolls back to the file beginning and starts generating events again. `expand` is reset. Otherwise, the `EndOfFileReached` exception is thrown.
- `expand` is used to turn bytes into events. Pass `Expand(timestampOffset)` to the constructor to use `timestampOffset` as the initial timestamp for the read file. See [[opalKellyAtisSepia::Expand]] for details.

`make_logObservable` can be used to create a log observable from functors:

```cpp
auto logObservable = opalKellyAtisSepia::make_logObservable(
    [](sepia::Event event) {
        // do something with event
    },
    [](std::exception_ptr exception) {
        // do something with exception
    },
    "/Users/Bob/Desktop/recording.oka",
    true,
    []() -> bool {
        return true;
    }
);
```

This example reads the file */Users/Bob/Desktop/recording.oka* and produces events in real time. It loops once the end of the file is reached.