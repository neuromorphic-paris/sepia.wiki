## Table of contents

1. [File format](#file-foramt) 
2. [Record an event stream](#record-an-event-stream)
3. [Play an event stream](#play-an-event-stream)

---

## File format

Sepia uses [Event Stream](https://github.com/neuromorphic-paris/eventStream) files. The different event stream types are represented with the `sepia::type` enumeration (see [[types]]). The objects used to read or write Event Stream files are templated with this enumeration.

## Record an event stream

To write an Event Stream file, you need to construct a `sepia::write<type>` object, and use it as an event handler. As an example:

```cpp
sepia::write<sepia::type::dvs> write(
    sepia::filename_to_ofstream("/path/to/file"), 
    320, 
    240); // create a write functor
sepia::dvs_event dvs_event{1000, 100, 100, true}; // create a DVS event
write(dvs_event); // add the event to the stream
write({2000, 100, 100, false}); // shorter syntax to create an event and append it to the stream
```

`sepia::write`'s first argument must be a `std::unique_ptr<std::ostream>`. Sepia provides the function `sepia::filename_to_ofstream` to generate such an object from a filename. 

The functions `sepia::dirname` and `sepia::join` can be combined with the `__FILE__` macro to resolve paths during compilation, which proves useful when writing C++ scripts. As an example, assuming the directory structure:
```
project
├── source
|   └── main.cpp
└── resources
    └── examples
        └── dvs.es
```
one can write in `main.cpp`:
```cpp
const auto filename = sepia::join({
    sepia::dirname(sepia::dirname(__FILE__)), 
    "resources", 
    "examples", 
    "dvs.es"});
```
`filename` is resolved to */absolute/path/to/project/resources/examples/dvs.es*. The compiled program can be run from any location and properly resolve the path, without an explicit absolute path. However, the program must be compiled again if the *project* directory is moved to another location.

## Play an event stream

`sepia::make_atisEventStreamObservable` has the following signature:

```cpp
std::unique_ptr<sepia::EventStreamObservable> sepia::make_atisEventStreamObservable(
    std::string filename,
    HandleEvent handleEvent,
    HandleException handleException,
    MustRestart mustRestart = falseFunction,
    sepia::EventStreamObservable::Dispatch dispatch = sepia::EventStreamObservable::Dispatch::synchronouslyButSkipOffset
);
```

- `filename` is the target *.es* file path.
- `handleEvent` is any object for which the expression `handleEvent(atisEvent)`, where atisEvent is a sepia::AtisEvent, is correct.
- `handleException` is any object for which the expression `handleException(exception)`, where exception is a std::exception_ptr, is correct.
- `mustRestart` is any object for which the expression `mustRestart()` is correct and returns a boolean.
- `dispatch` specifies when the events are dispatched. Since the events' timestamps' time reference is the time the camera was switched on, if the recording started ten seconds after the initial timestamp, then the first event will be dispatched ten seconds after the playback started. This can be very annoying. `dispatch` provides three ways to circumvent this issue:

  - `sepia::EventStreamObservable::Dispatch::synchronouslyButSkipOffset` will immediately dispatch the first event. The following events will be dispatched in real-time (waiting for the computer's clock).
  - `sepia::EventStreamObservable::Dispatch::synchronously` will read the events in real-time (waiting for the computer's clock). As an example, if the first event's timestamp is `1e6`, the log observable will wait for one second before dispatching the first event.
  - `sepia::EventStreamObservable::Dispatch::asFastAsPossible` will dispatch the events as fast as possible. The only limit is the time it takes to handle an event.
- `mustRestart` is any object for which the expression `mustRestart()` is correct and returns a boolean. If `true` is returned, the player will loop to the beginning when the end of the file is reached.