In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

`false_function` is used as default value for the `must_restart` parameter of Event Stream observables. The `must_restart` function is called when an event stream observable reaches the end of the associated file. It can be used to specify complex behaviors, and returns a boolean determining wether the observable should loop (restart reading from the file's beginning). The default `false_function`, which returns false, prevents looping.

`false_function` has the signature:

```cpp
namespace sepia {

    /// false_function is a function returning false.
    bool false_function();
}
```