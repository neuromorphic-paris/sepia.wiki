Sepia provides several classes to parse and validate JSON parameter files. These classes are organized as follows:

`sepia::Parameter`: abstract class inherited by: 
  - `sepia::ObjectParameter`: represents a JSON object
  - `sepia::ListParameter`: represents a JSON list
  - `sepia::BooleanParameter`: represents a JSON boolean
  - `sepia::NumberParameter`: represents a JSON number, inherited by:
    - `sepia::CharParameter`: represents a JSON number in the range `[0, 255]`
  - `sepia::StringParameter`: represents a JSON string, inherited by:
    - `sepia::EnumParameter`: represents a JSON string with discrete valid values