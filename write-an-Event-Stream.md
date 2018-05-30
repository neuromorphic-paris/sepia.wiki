## Table of contents

1. [file format](#file-format) 
2. [write](#write)

---

## file format

Sepia uses [Event Stream](https://github.com/neuromorphic-paris/eventStream) files. The different event stream types are represented with the [type](types) enumeration. The objects used to read or write Event Stream files are templated with this enumeration.

## write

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
