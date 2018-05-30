In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

`sepia::capture_exception` stores an exception pointer and notifies a condition variable. It is used by [sepia::join_observable](observable).


```cpp
namespace sepia {
    class capture_exception {
        public:
        capture_exception() = default;

        /// operator() handles an exception.
        virtual void operator()(std::exception_ptr exception)

        /// wait blocks until the held exception is set.
        virtual void wait();

        /// rethrow_unless raises the internally held exception unless it matches one of the given types.
        template <typename... Exceptions>
        void rethrow_unless();
    };
}
```
