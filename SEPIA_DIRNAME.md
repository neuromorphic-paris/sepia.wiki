In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

The `SEPIA_DIRNAME` macro provided by the Sepia header is resolved to the parent directory of the source file in which it is used. In conjuncture with `sepia::dirname` and `sepia::join`, it can be used to resolve absolute paths from relative paths during compilation.

The preprocessor symbol `COMPILER_WORKING_DIRECTORY` used by `DIRNAME` must point to the working directory of the compiler. This symbol can be set by a premake script with the instruction:
```lua
defines {'COMPILER_WORKING_DIRECTORY="' .. project().location .. '"'}
```
This instruction must appear after the `location` instruction.

The `SEPIA_DIRNAME` macro uses the `SEPIA_TOSTRING` and `SEPIA_STRINGIFY` macros, which convert a string from a symbol.