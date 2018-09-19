In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

`sepia::write` converts and writes events to a byte stream. It has the following signature:
```cpp
namespace sepia {
    template <type event_stream_type>
    class write {
        public:
        write(std::unique_ptr<std::ostream> event_stream, uint16_t width, uint16_t height); // width and height are ignored 
                                                                                            // if event_stream_type is type::generic
        write(std::unique_ptr<std::ostream> event_stream); // only available if event_stream_type is type::generic

        /// operator() handles an event.
        virtual void operator()(event<event_stream_type> event); 
    };
}
```

- `event_stream` is the byte stream to write to.
- `width` is used to specify the width in the Event Stream header. It must one more than the largest x coordinate in the stream. It is ignored if `event_stream_type` is `sepia::type::generic`.
- `height` is used to specify the height in the Event Stream header. It must one more than the largest y coordinate in the stream. It is ignored if `event_stream_type` is `sepia::type::generic`.
- `event` is the next event to encode in the byte stream.

`sepia::write` calls `sepia::write_to_reference` internally. The latter can be called directly to keep ownership of the stream. It has the following signature:

```cpp
namespace sepia {
    template <type event_stream_type>
    class write_to_reference<type::generic> {
        public:
        write_to_reference(std::ostream& event_stream, uint16_t width, uint16_t height); // width and height are ignored 
                                                                                         // if event_stream_type is type::generic
        write_to_reference(std::ostream& event_stream); // only available if event_stream_type is type::generic

        /// operator() handles an event.
        virtual void operator()(event<event_stream_type> event);
    };
}
```