`opalKellyAtisSepia::Compress` turns events into bytes. It uses the same compression as the one used by the ATIS for USB communication.

```cpp
namespace opalKellyAtisSepia {
    class Compress {
        public:
            Compress(int64_t timestampOffset = 0);
    };
}
```

- `timestampOffset` is the initial timestamp used to write the bytes.
