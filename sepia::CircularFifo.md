In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::CircularFifo` can be inherited to give a class a FIFO behavior. The FIFO works only with `sepia::Event` objects. It can be written and read concurrently from different threads.

```cpp
namespace sepia {
    class CircularFifo {
        public:
            CircularFifo(std::size_t size);

            /// push adds an event to the circular FIFO in a thread-safe manner, as long as one thread only is writting.
            /// If the event could not be inserted (FIFO full), false is returned.
            virtual bool push(Event event);

            /// pop remove an event from the circular FIFO in a thread-safe manner, as long as one thread only is reading.
            /// If the event could not be retrieved (FIFO empty), false is returned.
            virtual bool pop(Event& event);
    };
}
```

- `size` is the maximum number of objects held by the FIFO at once.