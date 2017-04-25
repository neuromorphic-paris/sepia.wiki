In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::AtisEventStreamWriter` encodes and writes the given events to a file.

```cpp
namespace sepia {

    /// AtisEventStreamWriter writes events to an Event Stream file.
    class AtisEventStreamWriter {
        public:
            EventStreamWriter();

            /// operator() handles an event.
            virtual void operator()(AtisEvent atisEvent);

            /// open is a thread-safe method to start logging events to the given file.
            virtual void open(const std::string& filename);

            /// close is a thread-safe method to stop logging the events and close the file.
            virtual void close();
    };
}
```