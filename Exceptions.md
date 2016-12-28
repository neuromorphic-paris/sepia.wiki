In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

Sepia defines the following exceptions:

```cpp
namespace sepia {

    /// UnreadableFile is thrown when an input file does not exist or is not readable.
    class UnreadableFile : public std::runtime_error {
        public:
            UnreadableFile(std::string filename);
    };
}
```

```cpp
namespace sepia {

    /// UnwritableFile is thrown whenan output file is not writable.
    class UnwritableFile : public std::runtime_error {
        public:
            UnwritableFile(std::string filename);
    };
}
```

```cpp
namespace sepia {

    /// WrongSignature is thrown when an input file does not have the expected signature.
    class WrongSignature : public std::runtime_error {
        public:
            WrongSignature(std::string filename);
    };
}
```

```cpp
namespace sepia {

    /// UnsupportedVersion is thrown when an Event Stream file uses an unsupported version.
    class UnsupportedVersion : public std::runtime_error {
        public:
            UnsupportedVersion(std::string filename);
    };
}
```

```cpp
namespace sepia {

    /// UnsupportedMode is thrown when an Event Stream file uses an unsupported mode.
    class UnsupportedMode : public std::runtime_error {
        public:
            UnsupportedMode(std::string filename);
    };
}
```

```cpp
namespace sepia {

    /// EndOfFile is thrown when the end of an input file is reached.
    class EndOfFile : public std::runtime_error {
        public:
            EndOfFile();
    };
}
```

```cpp
namespace sepia {

    /// NoDeviceConnected is thrown when device auto-select is called without devices connected.
    class NoDeviceConnected : public std::runtime_error {
        public:
            NoDeviceConnected(std::string deviceFamily);
    };
}
```

```cpp
namespace sepia {

    /// DeviceDisconnected is thrown when an active device is disonnected.
    class DeviceDisconnected : public std::runtime_error {
        public:
            DeviceDisconnected(std::string deviceName);
    };
}
```

```cpp
namespace sepia {

    /// ParseError is thrown when a JSON parse error occurs.
    class ParseError : public std::runtime_error {
        public:
            ParseError(std::string what, uint32_t line);
    };
}
```

```cpp
namespace sepia {

    /// ParameterError is a logical error regarding a parameter.
    class ParameterError : public std::logic_error {
        public:
            ParameterError(std::string what);
    };
}
```

[[Handle exceptions]] details when, why and how these exceptions are thrown.