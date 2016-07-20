`opalKellyAtisSepia::Compress` turns a sepia::Event stream into an unsigned char stream. It uses the same compression as the one used by the ATIS for USB communication. It is meant to be decoded with [[opalKellyAtisSepia::Expand]].

```cpp
namespace opalKellyAtisSepia {
    class Compress {
        public:
            Compress(int64_t timestampOffset = 0);
    };
}
```

- `timestampOffset` is the initial timestamp used to write the bytes.