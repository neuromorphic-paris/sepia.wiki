In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`sepia::Observable` is an empty class. It is a common type for components that generate events. It makes it possible to hold a pointer to an event generator (by definition, an observable) without knowing the handlers.

```cpp
namespace sepia {
    class Observable {
        public:
            Observable() = default;
    };
}
```

`sepia::SpecialisedObservable` is an abstract class that holds an event handler and an exception handler. It inherits `sepia::Observable`.

```cpp
namespace sepia {
    template <typename HandleEvent, typename HandleException>
    class SpecialisedObservable : public virtual Observable {
        public:
            SpecialisedObservable(HandleEvent handleEvent, HandleException handleException);
}
```

- `HandleEvent` is any type.
- `HandleException` is any type.