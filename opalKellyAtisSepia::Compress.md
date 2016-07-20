In header [&lt;opalKellyAtisSepia.hpp&gt;](../blob/master/source/opalKellyAtisSepia.hpp).

`opalKellyAtisSepia::Compress` turns a `sepia::Event` (see [[Types]]) stream into an unsigned char stream. It uses the same compression as the one used by the ATIS for USB communication. It is meant to be decoded with [[opalKellyAtisSepia::Expand]].

```cpp
namespace opalKellyAtisSepia {
    class Compress {
        public:
            Compress(int64_t timestampOffset = 0);

            /// operator() handles an event.
            virtual std::vector<unsigned char> operator()(sepia::Event event);
    };
}
```

- `timestampOffset` is the initial timestamp used to write the bytes.