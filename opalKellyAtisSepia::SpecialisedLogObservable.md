In header [&lt;opalKellyAtisSepia.hpp&gt;](../blob/master/source/opalKellyAtisSepia.hpp).

`opalKellyAtisSepia::SpecialisedLogObservable` is a simplified [[sepia::SpecialisedLogObservable|sepia::LogObservable]] constructor to use with the Opal Kelly Atis.
    
```cpp
namespace opalKellyAtisSepia {
    template <typename HandleEvent, typename HandleException>
    class SpecialisedLogObservable : public sepia::LogObservable<HandleEvent, HandleException, Expand> {
            SpecialisedLogObservable(
                HandleEvent handleEvent,
                HandleException handleException,
                std::string filename,
                sepia::LogObservable::Dispatch dispatch = sepia::LogObservable::Dispatch::synchronouslyAndSkipOffset,
                std::function<bool()> mustRestart = []() -> bool {
                    return false;
                },
                Expand expand = Expand()
            );
    };
}
```

- The statement `handleEvent(event)`, where `event` is a `sepia::Event`, must be valid.
- The statement `handleException(exception)`, is exception a `std::exception_ptr`, must be valid.
- `filename` is the target file path (absolute or relative to the compiled executable).
- `dispatch` specifies when the events are dispatched.
- `mustRestart` is a function called when the end of the file is reached. If this function returns `true`, the event reader rolls back to the file beginning and starts generating events again. `expand` is reset. Otherwise, the `EndOfFile` exception is thrown.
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
    sepia::LogObservable::Dispatch::synchronouslyAndSkipOffset,
    []() -> bool {
        return true;
    }
);
```

This example reads the file */Users/Bob/Desktop/recording.oka* and produces events in real time. It loops when the end of the file is reached.