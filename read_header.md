In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::read_header` checks the header and retrieves meta-information from the given stream.

```cpp
namespace sepia {
    header read_header(std::istream& event_stream);
}


header read_header(std::unique_ptr<std::istream> event_stream);