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

In order to write the events to an in-memory string, the function `sepia::write_to_reference<type>` can be used:
```cpp
std::stringstream stream;
sepia::write_to_reference<sepia::type::dvs> write(stream, 320, 240);
write({1000, 100, 100, true});
// stream.str() contains the encoded event
```

## Play an event stream

`sepia::make_observable<type>` calls its delegate whenever an event is available:
```cpp
auto observable = sepia::make_observable<sepia::dvs>(
    sepia::filename_to_ifstream("/path/to/file"),
    [](sepia::dvs_event dvs_event) {
        // do something with dvs_event
    },
    [](std::exception_ptr exception) {
        // do something when the stream is interrupted
    });
```

`sepia::make_observable<type>` has three optional parameters: `must_restart`, `dispatch` and `chunk_size`. 
- `must_restart` is called when the end of the stream is reached, and must return `true` if the stream is to be restarted from the top. It defaults to a function returning `false`. 
- `dispatch` specifies when the events are dispatched. Since the events' timestamps' time reference is the time the camera was switched on, if the recording started ten seconds after the initial timestamp, then the first event will be dispatched ten seconds after the playback started. Hence, `dispatch` provides three ways to handle time:
  - `sepia::dispatch::synchronously_but_skip_offset` (the default value) immediately dispatches the first event. The following events will be dispatched in real-time (waiting for the computer's clock).
  - `sepia::dispatch::synchronously` reads the events in real-time (waiting for the computer's clock). As an example, if the first event's timestamp is `1e6`, the observable will wait for one second before dispatching the first event.
  - `sepia::dispatch::as_fast_as_possible` dispatches the events as fast as possible. The only limit is the time it takes to handle an event.
- `chunk_size` sets the number of bytes read with each file access, and defaults to `1024`. The larger this value, the more memory is used. However, very small values tend to decrease performance.