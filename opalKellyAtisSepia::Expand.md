In header [&lt;opalKellyAtisSepia.hpp&gt;](../blob/master/source/opalKellyAtisSepia.hpp).

`opalKellyAtisSepia::Expand` turns an unsigned char stream into a sepia::Event stream. It is meant to work on unsigned char streams encoded with [[opalKellyAtisSepia::Compress]].

```cpp
namespace opalKellyAtisSepia {
    class Expand {
        public:
            Expand(int64_t timestampOffset = 0);

            /// operator() handles unsigned chars.
            virtual bool operator()(std::vector<unsigned char> bytes, sepia::Event& event)
    };
}
```

- `timestampOffset` is the initial timestamp used to read the bytes.