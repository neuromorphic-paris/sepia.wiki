In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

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
            );
    };
}
```

- The statement `handleEvent(event)`, where `handleEvent` is an `HandleEvent` and `event` is a `sepia::Event`, must be valid.
- The statement `handleException(exception)`, where `handleException` is a `HandleException` and `exception` is a `std::exception_ptr`, must be valid.
- `filename` is the target file path (absolute or relative to the compiled executable).
- The statement `expand(std::vector<unsigned char> bytes)` must be valid and return a `sepia::Event`.
- `signature` is the characters list written in the file beginning. It validates the file type.
- `eventLength` is the length of an event in bytes.
- `slowDownToRealTime`, if `true`, uses an internal clock to prevent events from being generated before their timestamp. Events are read as fast as possible otherwise.
- `mustRestart` is a function called when the end of the file is reached. If this function returns `true`, the event reader rolls back to the file beginning and starts generating events again. `expand` is reset. Otherwise, the `EndOfFileReached` exception is thrown.
