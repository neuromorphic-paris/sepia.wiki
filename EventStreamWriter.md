In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::EventStreamWriter` encodes and writes the given events to a file.

```cpp
namespace sepia {

    /// EventStreamWriter writes events to an Event Stream file.
    class EventStreamWriter {
        public:
            EventStreamWriter();

            /// operator() handles an event.
            virtual void operator()(Event event);

            /// open is a thread-safe method to start logging events to the given file.
            virtual void open(const std::string& filename);

            /// close is a thread-safe method to stop logging the events and close the file.
            virtual void close();
    };
}
```