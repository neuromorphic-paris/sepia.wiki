In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::Log` encodes and writes the given events to a file. It is an abstract class.

```cpp
namespace sepia {
    template <typename Compress>
    class Log {
        public:
            Log(Compress compress);

            /// operator() handles an event.
            virtual void operator()(Event event);

            /// writeTo is a thread-safe method to start logging the event stream to the given file.
            virtual void writeTo(std::string filename);

            /// stop is a thread-safe method to stop logging the events and close the file.
            virtual void stop();

            /// getSignature returns the log event handler signature.
            virtual std::string getSignature() const = 0;
    };
}
```

- The statement `compress(event)`, where `event` is a `sepia::Event`, must be valid and return a `std::vector<unsigned char>`.