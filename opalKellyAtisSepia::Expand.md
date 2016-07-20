In header [&lt;opalKellyAtisSepia.hpp&gt;](../blob/master/source/opalKellyAtisSepia.hpp).

`opalKellyAtisSepia::Expand` turns an unsigned char stream into a `sepia::Event` (see [[Types]]) stream. It is meant to work on unsigned char streams encoded with [[opalKellyAtisSepia::Compress]]. Since some bytes may represent timestamp overflows, expand may not return a event every time it is called. Therefore, it returns a boolean to tell wether an event was generated, and takes a reference to an event to be overridden as argument.

```cpp
namespace opalKellyAtisSepia {
    class Expand {
        public:
            Expand(int64_t timestampOffset = 0);

            /// operator() handles unsigned chars.
            virtual bool operator()(std::vector<unsigned char> bytes, sepia::Event& event);
    };
}
```

- `timestampOffset` is the initial timestamp used to read the bytes.