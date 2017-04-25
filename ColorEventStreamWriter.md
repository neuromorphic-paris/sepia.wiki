In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::ColorEventStreamWriter` encodes and writes the given events to a file.

```cpp
namespace sepia {

    /// ColorEventStreamWriter writes events to an Event Stream file.
    class ColorEventStreamWriter {
        public:
            ColorEventStreamWriter();

            /// operator() handles an event.
            virtual void operator()(ColorEvent colorEvent);

            /// open is a thread-safe method to start logging events to the given file.
            virtual void open(const std::string& filename);

            /// close is a thread-safe method to stop logging the events and close the file.
            virtual void close();
    };
}
```

- `colorEvent` is the event to be saved on disk.
- `filename` is the absolute path to the file where the events must be saved. It can also be a path relative to the compiled executable.
