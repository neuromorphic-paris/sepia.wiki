In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::ColorEventStreamWriter` encodes and writes the given color events to a file.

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
