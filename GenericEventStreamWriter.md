In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::GenericEventStreamWriter` encodes and writes the given events to a file.

```cpp
namespace sepia {

    /// GenericEventStreamWriter writes events to an Event Stream file.
    class GenericEventStreamWriter {
        public:
            GenericEventStreamWriter();

            /// operator() handles an event.
            virtual void operator()(GenericEvent genericEvent);

            /// open is a thread-safe method to start logging events to the given file.
            virtual void open(const std::string& filename);

            /// close is a thread-safe method to stop logging the events and close the file.
            virtual void close();
    };
}
```

- `genericEvent` is the event to be saved on disk.
- `filename` is the absolute path to the file where the events must be saved. It can also be a path relative to the compiled executable.
