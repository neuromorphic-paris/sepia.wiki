In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

`falseFunction` is used as default value for the `mustRestart` parameter of event stream observables. The `mustRestart` function is called when an event stream observable reaches the end of the associated file. It can be used to specify complex behaviors, and returns a boolean determining wether the observable should loop (restart reading from the file's beginning). The default `falseFunction`, which returns false, prevents looping.

`falseFunction` has the signature:

```cpp
namespace sepia {

    /// falseFunction is a function returning false.
    bool falseFunction();
}
```
