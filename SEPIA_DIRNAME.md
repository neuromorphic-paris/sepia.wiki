In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

The `SEPIA_DIRNAME` macro provided by the Sepia header is resolved to the parent directory of the source file in which it is used. In conjuncture with `sepia::dirname` and `sepia::join`, it can be used to resolve absolute paths from relative paths during compilation.

The preprocessor symbol `SEPIA_COMPILER_WORKING_DIRECTORY` used by `SEPIA_DIRNAME` must point to the working directory of the compiler. This symbol can be set by a premake script with the instruction:
```lua
defines {'SEPIA_COMPILER_WORKING_DIRECTORY="' .. project().location .. '"'}
```

The `SEPIA_DIRNAME` macro uses the `SEPIA_TOSTRING` and `SEPIA_STRINGIFY` macros, which convert a symbol's value to a string.

The three macros `SEPIA_DIRNAME`, `SEPIA_TOSTRING` and `SEPIA_STRINGIFY` are only available if `SEPIA_COMPILER_WORKING_DIRECTORY` is defined.