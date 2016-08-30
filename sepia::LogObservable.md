In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::LogObservable` reads and decodes events from a file. It inherits [[Observable]].

```cpp
namespace sepia {
    class LogObservable : public virtual Observable {
        public:

            /// Dispatch specifies when the events are dispatched.
            enum class Dispatch {
                synchronouslyAndSkipOffset;
                synchronously;
                asFastAsPossible;
            };
    };
}
```

`sepia::LogObservable::Dispatch` describes how the events are read from the file:
  - `synchronouslyAndSkipOffset` will immediately dispatch the first event. The following events will be dispatched in real-time (waiting for the computer's clock).
  - `synchronously` will read the events in real-time (waiting for the computer's clock). As an example, if the first event's timestamp is `1e6`, the log observable will wait for one second before dispatching the first event.
  - `asFastAsPossible` will dispatch the events as fast as possible. The only limit is the time it takes to handle an event.

`sepia::SpecialisedLogObservable` is a template-specialized log observable.

```cpp
namespace sepia {
    template <typename HandleEvent, typename HandleException, typename Expand>
    class SpecialisedLogObservable : public SpecialisedObservable<HandleEvent, HandleException> {
        public:
            SpecialisedLogObservable(
                HandleEvent handleEvent,
                HandleException handleException,
                std::string filename,
                Expand expand,
                std::string signature,
                std::size_t eventLength,
                bool slowDownToRealTime = false,
                LogObservable::Dispatch dispatch = LogObservable::Dispatch::synchronouslyAndSkipOffset,
                std::function<bool()> mustRestart = []() -> bool {
                    return false;
                }
            );
    };
}
```

- The statement `handleEvent(event)`, where `event` is a `sepia::Event`, must be valid.
- The statement `handleException(exception)`, where `exception` is a `std::exception_ptr`, must be valid.
- `filename` is the target file path (absolute or relative to the compiled executable).
- The statement `expand(bytes, event)`, where `byte` is a `std::vector<unsigned char>` and `event` a `sepia::Event&`, must be valid and return a boolean.
- `signature` is the characters list written at the beginning of the file. It validates the file type.
- `eventLength` is the length of an event in bytes.
- `dispatch` describes how the events are read from the file.
- `slowDownToRealTime`, if `true`, uses an internal clock to prevent events from being generated before their timestamp. Events are read as fast as possible otherwise.
- `mustRestart` is a function called when the end of the file is reached. If this function returns `true`, the event reader rolls back to the file beginning and starts generating events again. `expand` is reset. Otherwise, the `EndOfFile` exception is thrown.