## Table of contents

1. [File format](#file-foramt) 
2. [Record an event stream](#record-an-event-stream)
3. [Play an event stream](#play-an-event-stream)

---

## File format

Sepia uses [Event Stream](https://github.com/neuromorphic-paris/eventStream) files.

## Record an event stream

To write an Event Stream file, you need to construct a `sepia::AtisEventStreamWriter` object, and use it as an event handler. Pass a reference to the `sepia::EventStreamWriter` to your handlers cascade to be able to start and stop it.

As an example:

```cpp
sepia::AtisEventStreamWriter atisEventStreamWriter; // create an eventStreamWriter

auto camera = opalKellyAtisSepia::make_camera(
    make_f(
        make_g(
            std::ref(atisEventStreamWriter)
        )
    ),
    handleException()
)

// everything below can be safely called from an other thread
atisEventStreamWriter.open("/Users/Bob/Desktop/recording.es"); // start writing to the file /Users/Bob/Desktop/recording.es
                                                               // a path relative to the executable can be used as well
atisEventStreamWriter.close(); // stop logging
atisEventStreamWriter.open("/Users/Bob/Desktop/recording-2.es"); // restart logging
                                                                 // writing to /Users/Bob/Desktop/recording.es again
                                                                 // would erase the existing file
```

If you do not call `eventStreamWriter.close()`, it will be called for you when the program ends. However, using *Control-C* may result in event loss. The events' timestamps' time reference (the timestamp `0`) is the time the camera was switched on. Therefore, it is possible to retrieve the time difference between two recordings (if the camera was not switched off or reset in-between).  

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
