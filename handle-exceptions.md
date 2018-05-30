## Table of contents

1. [the exceptions' role](#the-exceptions-role)
2. [file exceptions](#file-exceptions)
3. [stream readers exceptions](#stream-readers-exceptions)
4. [parameter exceptions](#parameter-exceptions)

---

## the exceptions' role

In C++, any function can notify an error with the syntax `throw std::exception()`. The error handling is performed by try-catch blocks:

```cpp
try {
    // lines likely to generate an exception
    // the exception can be thrown within a function called by these lines
} catch (const std::exception& exception) {
    // these lines are executed only if an exception occurred
}
// the normal execution restarts here, wether or not an exception occurred 
```

It is possible to catch only a given type of exception. As an example, to catch only runtime errors, use:
```cpp
try {
    // lines likely to generate an error with the type std::runtime_error (or any type inheriting std::runtime_error)
} catch (const std::runtime_error& exception) {
    // these lines are executed only if a runtime_error occurred
    // other exceptions will interrupt the current function
    // if the current function in main(), it will interrupt the program
}
```

You can specify a different behavior for different kind of errors:
```cpp
try {
    // lines likely to generate an exception
} catch (const std::runtime_error& exception) {
    // these lines are executed only if a runtime_error occurred
} catch (const std::logic_error& exception) {
    // these lines are executed only if a logic_error occurred
}
```

There are two places where exceptions are likely to be generated in the Sepia library. The first one is the observables constructors, an observable being defined as anything generating events, such as a camera or an Event Stream observable. The second one is the observables runtime. The later call the `handle_exception` function.

Constructor exceptions occur when the observable initialization failed: the camera was not plugged in, the target file does not exist... They can be caught with the following syntax:

```cpp
try {
    sepia::make_observable<sepia::type::dvs>(stream, handle_event, handle_exception);
} catch (const std::runtime_error& exception) {
    // these lines are executed if the observable initialization failed
    // call exception.what() to get the error message
}
```

Runtime exceptions occur if something interrupted the event stream: the camera was disconnected, the end of the file was reach... Since they occur on an other thread, they are wrapped in `exception_ptr` objects, and sent to the `handle_exception` callback. To use them in a try-catch block, you need to rethrow these exceptions from the exception handler (or store them in a variable and rethrow them later). They can be caught with the following syntax:

```cpp
try {
    sepia::make_observable(
        stream,
        handle_event, 
        [](std::exception_ptr exception_pointer) {
            try {
                std::rethrow_exception(exception_pointer);
            } catch(const std::runtime_error& exception) {
                // these lines are executed if something interrupted the event stream
                // call exception.what() to get the error message  
            }
        }
    );
} catch (const std::runtime_error& exception) {
    // these lines are executed if the camera initialization failed
    // call exception.what() to get the error message
}
```

There are two kinds of exceptions inherited by exceptions of the Sepia library. The first one, `std::logic_error`, reports a programing error that could have been avoided before compilation: as an example, a parameter does not respect a constraint checked at runtime. The second one, `std::runtime_error`, is caused by an external factor: as an example, the camera is disconnected or the read file does not exist. Most applications should take care of runtime errors, to send the user a proper message. However, it is better not to catch logic errors: let the application crash, solve the bug, restart.

The following sections list the type and meaning of the exceptions thrown by Sepia's functions.

## file exceptions

The following exception can be thrown by `filename_to_ifstream`: 
  - `unreadable_file` (inherits `std::runtime_error`): the given file does not exist or cannot be read.

The following exception can be thrown by `filename_to_ofstream`: 
  - `unwritable_file` (inherits `std::runtime_error`): the given file cannot be written to.

## stream readers exceptions

The following exceptions can be throw by `sepia::read_header` and `sepia::make_observable` during construction:
  - `wrong_signature` (inherits `std::runtime_error`): the given stream does not have the expected format.
  - `unsupported_version` (inherits `std::runtime_error`): the given stream does not use a supported version.
  - `incomplete_header` (inherits `std::runtime_error`): the end of file was reached before the end of the header.

The following exception can be throw by `sepia::make_observable` during construction:
  - `unsupported_event_type` (inherits `std::runtime_error`): the given stream does not use the expected event type. 

The following exceptions can be given as `std::exception_ptr` to the function `handle_exception` of an observable:
  - `coordinates_overflow` (inherits `std::runtime_error`): the given stream contains an event which coordinates overflow the width and height given by the header.
  - `end_of_file` (inherits `std::runtime_error`): the *.es* file end was reached (not thrown if `must_restart` returned `true`).

## write exceptions

The following exception can be throw by `sepia::write` when called as a functor:
  - `coordinates_overflow`: (inherits `std::runtime_error`): the given event's coordinates overflow the width and height given during construction.
  - `std::logic_error`: the event's timestamp is smaller than the previous one's.

## parameter exceptions

The following exception can be thrown by `sepia::parameter::load(const sepia::parameter&)`:
  - `std::logic_error`: the given parameter subset is not valid.