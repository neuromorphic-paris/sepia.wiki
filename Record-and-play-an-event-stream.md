## Table of contents

1. [File format](#file-foramt)
2. [Record an event stream](#record-an-event-stream)
3. [Play an event stream](#play-an-event-stream)

---

## File format

Sepia uses [Event Stream](https://github.com/neuromorphic-paris/eventStream) files. They are binary files with the following content:
  - The thirteen first bytes are `0x6f`, `0x70`, `0x61`, `0x6c`, `0x4b`, `0x65`, `0x6c`, `0x6c`, `0x79`, `0x41`, `0x74`, `0x69`, `0x73` (`opalkellyatis` in ASCII).
  - Every following group of 4 bytes represents an event. Special events increment the timestamp offset. See `opalKellyAtisSepia::Expand` for the conversion function from these bytes to event objects.

## Record an event stream

To record an event stream, you need to create a `opalKellyAtisSepia::Log`, and use it as an event handler. Pass a reference to the `opalKellyAtisSepia::Log` to your handlers cascade to be able to start and top it. Since template cannot deduce references, you need to explicitly specify the handler type (`opalKellyAtisSepia::Log&`) to the `make_` function.

As an example:

```cpp
opalKellyAtisSepia::Log log; // create a log handler
auto& logReference = log; // create a reference to the log object

auto camera = opalKellyAtisSepia::make_camera(
    make_f(
        make_g<opalKellyAtisSepia::Log&>(
            logReference
        )
    ),
    handleException()
)

// everything below can be safely called from an other thread
log.start("/Users/Bob/Desktop/recording.oka"); // start logging to the file /Users/Bob/Desktop/recording.oka
                                               // a path relative to the executable can be used as well
log.stop(); // stop logging
log.start("/Users/Bob/Desktop/recording-2.oka"); // restart logging
                                                 // logging to /Users/Bob/Desktop/recording.oka would erase 
                                                 // the existing file
```

If you do not call `log.stop()`, it will be called for you when the program ends. However, using *Control-C* may result in event loss. The events' timestamps' time reference (the timestamp `0`) is the time the camera was switched on. Therefore, it is possible to retrieve the time difference between two recordings (if the camera was not switched off or reset in-between).  

## Play an event stream

The component to play an event stream behaves like a camera. `opalKellyAtisSepia::make_logObservable` has the following signature:

```cpp
std::unique_ptr<sepia::Observable> opalKellyAtisSepia::make_logObservable(
    HandleEvent handleEvent,
    HandleException handleException,
    std::string filename,
    sepia::LogObservable::Dispatch dispatch = sepia::LogObservable::Dispatch::synchronouslyAndSkipOffset,
    MustRestart mustRestart = []() -> bool {
        return false;
    },
    opalKellyAtisSepia::Expand expand = opalKellyAtisSepia::Expand()
);
```

- `handleEvent` is any object for which the expression `handleEvent(sepia::Event event)` is correct.
- `handleException` is any object for which the expression `handleException(std::exception_ptr exception)` is correct.
- `filename` is the target *.oka* file path.
- `dispatch` specifies when the events are dispatched. Since the events' timestamps' time reference is the time the camera was switched on, if the recording started ten seconds after the initial timestamp, then the first event will be dispatched ten seconds after the playback started. This can be very annoying. `dispatch` provides three ways to circumvent this issue:

  - `sepia::LogObservable::Dispatch::synchronouslyAndSkipOffset` will immediately dispatch the first event. The following events will be dispatched in real-time (waiting for the computer's clock).
  - `sepia::LogObservable::Dispatch::synchronously` will read the events in real-time (waiting for the computer's clock). As an example, if the first event's timestamp is `1e6`, the log observable will wait for one second before dispatching the first event.
  - `sepia::LogObservable::Dispatch::asFastAsPossible` will dispatch the events as fast as possible. The only limit is the time it takes to handle an event.
- `mustRestart` is any object for which the expression `mustRestart()` is correct and returns a boolean. If `true` is returned, the player will loop to the beginning when the end of the file is reached.
- `expand` is used to turn read bytes arrays into event objects. `opalKellyAtisSepia::Expand` takes the initial timestamp (defaults to zero) as parameter. The timestamp is reset to that initial value if and when the player loops.