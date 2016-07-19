`sepia::Split` separates a stream of events into a stream of change detections and a stream of threshold crossings.

```cpp
namespace sepia {
 template <typename HandleChangeDetection, typename HandleThresholdCrossing>
    class Split {
        public:
            Split(HandleChangeDetection handleChangeDetection, HandleThresholdCrossing handleThresholdCrossing);

            /// operator() handles an event.
            virtual void operator()(Event event);
    }
}
``` 

It is possible to create a `sepia::Split` from functors with `sepia::make_split`.

```cpp
auto split = sepia::make_split(
    [](sepia::ChangeDetection changeDetection) {
        // do something with changeDetection
    },
    [](sepia::ThresholdCrossing thresholdCrossing) {
        // do something with thresholdCrossing
    }
)
```
