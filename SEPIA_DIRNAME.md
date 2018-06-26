In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

The `SEPIA_DIRNAME` macro provided by the Sepia header is resolved to the parent directory of the source file in which it is used. In conjuncture with `sepia::dirname` and `sepia::join`, it can be used to resolve absolute paths from relative paths during compilation.

The preprocessor symbol `SEPIA_COMPILER_WORKING_DIRECTORY` used by `SEPIA_DIRNAME` must point to the working directory of the compiler. This symbol can be set by a premake script with the instruction:
```lua
defines {'SEPIA_COMPILER_WORKING_DIRECTORY="' .. project().location .. '"'}
```

The Sepia header also defines the `SEPIA_TOSTRING` and `SEPIA_STRINGIFY` macros under non-Windows platforms, and the function `SEPIA_TRANSLATE` under Windows. These definitions are used by `SEPIA_DIRNAME`, but should not be used elsewhere since they are platform-dependent.

`SEPIA_DIRNAME`, `SEPIA_TOSTRING`, `SEPIA_STRINGIFY` and `SEPIA_TRANSLATE` are not defined if  `SEPIA_COMPILER_WORKING_DIRECTORY` is not defined.