In header [&lt;sepia.hpp&gt;](../blob/master/source/sepia.hpp).

Sepia provides several classes to parse and validate JSON parameter files. These classes are organized as follows:

[sepia::parameter](#sepiaparameter) is an abstract class inherited by: 
  - [sepia::object_parameter](#sepiaobject_parameter) represents a JSON object
  - [sepia::list_parameter](#sepialist_parameter) represents a JSON list
  - [sepia::boolean_parameter](#sepiaboolean_parameter) represents a JSON boolean
  - [sepia::number_parameter](#sepianumber_parameter) represents a JSON number, inherited by:
  - [sepia::char_parameter](#sepiachar_parameter) represents a JSON number in the range `[0, 255]`
  - [sepia::string_parameter](#sepiastring_parameter) represents a JSON string, inherited by:
  - [sepia::enum_parameter](#sepiaenum_parameter) represents a JSON string with discrete valid values

[sepia::unvalidated_parameter](#sepiaunvalidated_parameter) is a union-like class to represent either a JSON stream to be validated or a parameter subset to be validated.

## sepia::parameter

`sepia::parameter` is defined as follows:

```cpp
namespace sepia {
    class Parameter {
        public:
            Parameter() = default;

            /// getListParameter is used to retrieve a list parameter.
            /// It must be given a vector of strings which contains the parameter key (or keys for nested object parameters).
            /// An error is raised at runtime if the parameter is not a list.
            virtual const ListParameter& getListParameter(const std::vector<std::string>& keys) const;

            /// getBoolean is used to retrieve a boolean parameter.
            /// It must be given a vector of strings which contains the parameter key (or keys for nested object parameters).
            /// An error is raised at runtime if the parameter is not a boolean.
            virtual bool getBoolean(const std::vector<std::string>& keys) const;

            /// getNumber is used to retrieve a numeric parameter.
            /// It must be given a vector of strings which contains the parameter key (or keys for nested object parameters).
            /// An error is raised at runtime if the parameter is not a number.
            virtual double getNumber(const std::vector<std::string>& keys) const;

            /// getString is used to retrieve a string parameter.
            /// It must be given a vector of strings which contains the parameter key (or keys for nested object parameters).
            /// An error is raised at runtime if the parameter is not a string.
            virtual std::string getString(const std::vector<std::string>& keys) const;

            /// load sets the parameter value from a string which contains JSON data.
            /// The given data is validated in the process.
            virtual void load(const std::string& jsonData);

            /// getListParameter is called by a parent parameter when accessing a list value.
            virtual const ListParameter& getListParameter(
                const std::vector<std::string>::const_iterator,
                const std::vector<std::string>::const_iterator
            ) const;

            /// getBoolean is called by a parent parameter when accessing a boolean value.
            virtual bool getBoolean(const std::vector<std::string>::const_iterator, const std::vector<std::string>::const_iterator) const;

            /// getNumber is called by a parent parameter when accessing a numeric value.
            virtual double getNumber(const std::vector<std::string>::const_iterator, const std::vector<std::string>::const_iterator) const;

            /// getString is called by a parent parameter when accessing a string value.
            virtual std::string getString(const std::vector<std::string>::const_iterator, const std::vector<std::string>::const_iterator) const;

            /// clone generates a copy of the parameter.
            virtual std::unique_ptr<Parameter> clone() const = 0;

            /// load is called by a parent parameter when loading JSON data.
            virtual std::string::const_iterator load(std::string::const_iterator begin, std::string::const_iterator fileEnd, uint32_t& line) = 0;

            /// load sets the parameter value from an other parameter.
            /// The other parameter must a subset of this parameter, and is validated in the process.
            virtual void load(const Parameter& parameter) = 0;

    };
}
```

- `keys` is an ordered list of keys to access. As an example, to access `bias` in the structure:

```json
{
    "first category": {
        "first sub-category": {
            "bias": 230
        }
    },
    "second category": {}
}
```

`keys` must have the value `std::vector<std::string({"first category", "first sub-category", "bias"})`.

## sepia::ObjectParameter

`sepia::ObjectParameter` inherits `sepia::Parameter`, and exposes `begin` and `end` methods for range-based for loops. `sepia::ObjectParameter`'s constructor can be given any even number of arguments, and each pair of arguments must be a key and a unique pointer to a `Parameter` object. 

```cpp
namespace sepia {
    class ObjectParameter : public Parameter {
        public:
            // the actual definition of the variadic constructor is omitted here.
        
            /// begin returns an iterator to the beginning of the contained parameters map.
            virtual std::unordered_map<std::string, std::unique_ptr<Parameter>>::const_iterator begin() const;

            /// end returns an iterator to the end of the contained parameters map.
            virtual std::unordered_map<std::string, std::unique_ptr<Parameter>>::const_iterator end() const;
}
```

The following creates a `Parameter` for JSON validation:

```cpp
auto parameter = sepia::make_unique<sepia::ObjectParameter>(
    "name", sepia::make_unique<sepia::StringParameter>(""),
    "value", sepia::make_unique<sepia::CharParameter>(200)
);
```

It would validate JSON files with a structure such as:
```json
{
    "name": "impressiveBias",
    "value": 250
}
```

## sepia::ListParameter

`sepia::ListParameter` inherits `sepia::Parameter`, and exposes `size`, `begin` and `end` methods for element counting and range-based for loops. `sepia::ListParameter`'s constructor must be given at least one argument, and each argument must be a unique pointer to a `Parameter` object. The last argument is used as a template to parse and validate the elements from a JSON list. The previous arguments are default values.

```cpp
namespace sepia {
    class ListParameter : public Parameter {
        public:  
            // the actual definition of the variadic constructor is omitted here.

            /// size returns the list number of elements
            virtual std::size_t size() const;

            /// begin returns an iterator to the beginning of the contained parameters vector.
            virtual std::vector<std::unique_ptr<Parameter>>::const_iterator begin() const;

            /// end returns an iterator to the end of the contained parameters vector.
            virtual std::vector<std::unique_ptr<Parameter>>::const_iterator end() const;
    };
}
```

The following creates a `Parameter` that can validate a list of chars. It defaults to a list with two elements (`200` and `201`):

```cpp
auto parameter = sepia::make_unique<sepia::ListParameter>(
   sepia::make_unique<sepia::CharParameter>(200),
   sepia::make_unique<sepia::CharParameter>(201), 
   sepia::make_unique<sepia::CharParameter>(202)
);
```

## sepia::BooleanParameter

`sepia::BooleanParameter` is a boolean parameter with a default value.

```cpp
namespace sepia {
    class BooleanParameter : public Parameter {
        public:
            BooleanParameter(const bool& value);
    };
}
```

- `value` is the default value.


## sepia::NumberParameter

`sepia::NumberParameter` represents a number parameter with a minimum and maximum value.

```cpp
namespace sepia {
    class NumberParameter : public Parameter {
        public:
            NumberParameter(const double& value, const double& minimum, const double& maximum, const bool& isInteger);
    };
}
```

- `value` is the default value.
- `minimum` is the smallest valid value. `load` will throw if a smaller value is given. The default value is checked as well.
- `maximum` is larger than the largest valid value. `load` will throw if a larger or equal value is given. The default value is checked as well.
- `isInteger` determines wether the value must be an integer.

## sepia::CharParameter

`sepia::CharParameter` is a specialised `sepia::NumberParameter` with `0` as `minimum`, `256` as `maximum` and `true` as `isInteger`.

```cpp
namespace sepia {
    class CharParameter : public NumberParameter {
        public:
            CharParameter(const double& value);
    };
}
```

- `value` is the default value.

## sepia::StringParameter

`sepia::StringParameter` validates a JSON string.

```cpp
namespace sepia {
    class StringParameter : public Parameter {
        public:
            StringParameter(const std::string& value);
    };
}
```

- `value` is the default value.

## sepia::EnumParameter

`sepia::EnumParameter` checks wether a JSON string is within a set of values.

```cpp
namespace sepia {
    class EnumParameter : public StringParameter {
        public:
            EnumParameter(const std::string& value, const std::unordered_set<std::string>& availableValues);
    };
}
```

- `value` is the default value.
- `availableValue` is a set of acceptable values. `load` will throw if the given value is not in this set. The default value is checked as well.

## sepia::UnvalidatedParameter

`sepia::UnvalidatedParameter` holds either a string or a unique pointer to a `Parameter`. The string is read from a file.

```cpp
namespace sepia {
    class UnvalidatedParameter {
        public:
            UnvalidatedParameter(const std::string& jsonFilename);
            UnvalidatedParameter(std::unique_ptr<Parameter> parameter);

            /// isString returns true if the object was constructed as a string.
            virtual bool isString() const;

            /// jsonData returns the json data inside the given filename.
            /// An error is thrown if the object was constructed with a parameter.
            virtual const std::string& jsonData() const;

            /// parameter returns the provided parameter.
            /// An error is thrown if the object was consrtructed with a string.
            virtual const Parameter& parameter() const;
    };
}
```

- `jsonFilename` is the path of the JSON file to be read.
- `parameter` is the parameter subset to be held.