In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::write` converts and writes events to a byte stream. It has the following signature:
```cpp
namespace sepia {
    template <type event_stream_type>
    class write {
        public:
        write(std::unique_ptr<std::ostream> event_stream, uint16_t width, uint16_t height);
        write(std::unique_ptr<std::ostream> event_stream); // only available if event_stream_type is type::generic

        /// operator() handles an event.
        virtual void operator()(event<event_stream_type> event); 
    };
}
```

- `event_stream` is the byte stream to write to.
- `width` is used to specify the width in the Event Stream header. It is ignored if `event_stream_type` is `sepia::type::generic`.
- `height` is used to specify the width in the Event Stream header. It is ignored if `event_stream_type` is `sepia::type::generic`.
- `event` is the next event to encode in the byte stream.

`sepia::write` calls `sepia::write_to_reference` internally. The latter can be called directly to keep ownership of the stream. It has the following signature:

```cpp
namespace sepia {
    template <type event_stream_type>
    class write_to_reference<type::generic> {
        public:
        write(std::ostream& event_stream, uint16_t width, uint16_t height);
        write(std::ostream& event_stream); // only available if event_stream_type is type::generic

        /// operator() handles an event.
        virtual void operator()(event<event_stream_type> event);
    };
}
```

`sepia::write_to_reference` calls `sepia::write_header` internally. The latter has the following signature:
```cpp
namespace sepia {
    template <type event_stream_type>
    void write_header(std::ostream& event_stream, uint16_t width, uint16_t height);
}
```
The `width` and `height` arguments can be omitted if `event_stream_type` is `sepia::type::generic`. 
