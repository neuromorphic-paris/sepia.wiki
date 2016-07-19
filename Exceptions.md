Sepia defines the following exceptions:

```cpp
namespace sepia {
    /// UnreadableFile is thrown when an input file does not exist or is not readable.
    class UnreadableFile : public std::runtime_error;
}
```

```cpp
namespace sepia {
    /// UnwritableFile is thrown whenan output file is not writable.
    class UnwritableFile : public std::runtime_error;
}
```

```cpp
namespace sepia {
    /// WrongSignature is thrown when an input file does not have the expected signature.
    class WrongSignature : public std::runtime_error;
}
```

```cpp
namespace sepia {
    /// EndOfFile is thrown when the end of an input file is reached.
    class EndOfFile : public std::runtime_error;
}
```

```cpp
namespace sepia {
    /// NoDeviceConnected is thrown when device auto-select is called without devices connected.
    class NoDeviceConnected : public std::runtime_error;
}
```

```cpp
namespace sepia {
    /// DeviceDisconnected is thrown when an active device is disonnected.
    class DeviceDisconnected : public std::runtime_error;
}
```

```cpp
namespace sepia {
    /// ParseError is thrown when a JSON parse error occurs.
    class ParseError : public std::runtime_error;
}
```

```cpp
namespace sepia {
    /// ParameterError is a logical error regarding a parameter.
    class ParameterError : public std::logic_error;
}
```
