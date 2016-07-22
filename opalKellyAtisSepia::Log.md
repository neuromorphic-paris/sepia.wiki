In header [&lt;opalKellyAtisSepia.hpp&gt;](../blob/master/source/opalKellyAtisSepia.hpp).

`opalKellyAtisSepia::Log` is a simplified [[sepia::Log]] constructor to use with the Opal Kelly Atis.

```cpp
namespace opalKellyAtisSepia {
    class Log : public sepia::Log<Compress> {
        public:

            /// siganture is a string identifying the file type.
            static std::string signature();

            Log(Compress compress = Compress());
    };
}
```

- `compress` is used to turn events into bytes. Pass `Compress(timestampOffset)` to the constructor to use `timestampOffset` as the initial timestamp in the log file. See [[opalKellyAtisSepia::Compress]] for details.