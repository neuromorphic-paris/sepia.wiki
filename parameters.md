In header ["../third_party/sepia/source/sepia.hpp"](../blob/master/source/sepia.hpp)

Sepia provides several classes to parse and validate JSON parameter files. These classes are organized as follows:

[sepia::parameter](#sepiaparameter) is an abstract class inherited by: 
  - [sepia::object_parameter](#sepiaobject_parameter) represents a JSON object
  - [sepia::array_parameter](#sepiaarray_parameter) represents a JSON array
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
    class parameter {
        public:
        parameter() = default;

        /// get_array_parameter is used to retrieve a list parameter.
        /// It must be given a vector of strings which contains the parameter key (or keys for nested object
        /// parameters). An error is raised at runtime if the parameter is not a list.
        virtual const array_parameter& get_array_parameter(const std::vector<std::string>& keys = {}) const;

        /// get_boolean is used to retrieve a boolean parameter.
        /// It must be given a vector of strings which contains the parameter key (or keys for nested object
        /// parameters). An error is raised at runtime if the parameter is not a boolean.
        virtual bool get_boolean(const std::vector<std::string>& keys = {}) const;

        /// get_number is used to retrieve a numeric parameter.
        /// It must be given a vector of strings which contains the parameter key (or keys for nested object
        /// parameters). An error is raised at runtime if the parameter is not a number.
        virtual double get_number(const std::vector<std::string>& keys = {}) const;

        /// get_string is used to retrieve a string parameter.
        /// It must be given a vector of strings which contains the parameter key (or keys for nested object
        /// parameters). An error is raised at runtime if the parameter is not a string.
        virtual std::string get_string(const std::vector<std::string>& keys = {}) const;

        /// parse sets the parameter value from a JSON stream owned by the caller.
        /// The given data is validated in the process.
        /// The stream must be reset afterwards to be used again:
        ///     json_stream.clear();
        ///     json_stream.seekg(0, std::istream::beg);
        virtual void parse(std::istream& json_stream);

        /// parse sets the parameter value from a JSON stream.
        /// The given data is validated in the process.
        virtual void parse(std::unique_ptr<std::istream> json_stream);

        /// load sets the parameter value from an other parameter.
        /// The other parameter must a subset of this parameter, and is validated in the process.
        virtual void load(const parameter& parameter) = 0;

        /// parse_or_load sets the parameter value from an unvalidated_parameter.
        virtual void parse_or_load(std::unique_ptr<sepia::unvalidated_parameter> unvalidated_parameter);

        /// get_array_parameter is called by a parent parameter when accessing a list value.
        virtual const array_parameter& get_array_parameter(
            const std::vector<std::string>::const_iterator,
            const std::vector<std::string>::const_iterator) const;

        /// get_boolean is called by a parent parameter when accessing a boolean value.
        virtual bool get_boolean(
            const std::vector<std::string>::const_iterator,
            const std::vector<std::string>::const_iterator) const;

        /// get_number is called by a parent parameter when accessing a numeric value.
        virtual double get_number(
            const std::vector<std::string>::const_iterator,
            const std::vector<std::string>::const_iterator) const;

        /// get_string is called by a parent parameter when accessing a string value.
        virtual std::string get_string(
            const std::vector<std::string>::const_iterator,
            const std::vector<std::string>::const_iterator) const;

        /// clone generates a copy of the parameter.
        virtual std::unique_ptr<parameter> clone() const = 0;

        /// parse_with_counts is called by a parent parameter when loading JSON data.
        virtual void
        parse_with_counts(std::istream& json_stream, std::size_t& character_count, std::size_t& line_count) = 0;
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

## sepia::object_parameter

`sepia::object_parameter` inherits `sepia::parameter`, and exposes `begin` and `end` methods for range-based for loops. `sepia::object_parameter`'s constructor can be given any even number of arguments, and each pair of arguments must be a key and a unique pointer to a `sepia::parameter` object. 

```cpp
namespace sepia {
    class object_parameter : public parameter {
        public:
        // the actual definition of the variadic constructor is omitted here.
        
        /// begin returns an iterator to the beginning of the contained parameters map.
        virtual std::unordered_map<std::string, std::unique_ptr<Parameter>>::const_iterator begin() const;

        /// end returns an iterator to the end of the contained parameters map.
        virtual std::unordered_map<std::string, std::unique_ptr<Parameter>>::const_iterator end() const;
}
```

The following code creates a `parameter` for JSON validation:

```cpp
auto parameter = sepia::make_unique<sepia::object_parameter>(
    "name", sepia::make_unique<sepia::string_parameter>(""),
    "value", sepia::make_unique<sepia::char_parameter>(200)
);
```

It would validate JSON files with a structure such as:
```json
{
    "name": "impressiveBias",
    "value": 250
}
```

## sepia::array_parameter

`sepia::array_parameter` inherits `sepia::parameter`, and exposes `size`, `begin` and `end` methods for element counting and range-based for loops. `sepia::array_parameter`'s constructor must be given at least one argument, and each argument must be a unique pointer to a `parameter` object. The last argument is used as a template to parse and validate the elements from a JSON list. The previous arguments are default values.

```cpp
namespace sepia {
    class array_parameter : public parameter {
        public:  
        // the actual definition of the variadic constructor is omitted here.

        /// size returns the list number of elements
        virtual std::size_t size() const;

        /// begin returns an iterator to the beginning of the contained parameters vector.
        virtual std::vector<std::unique_ptr<parameter>>::const_iterator begin() const;

        /// end returns an iterator to the end of the contained parameters vector.
        virtual std::vector<std::unique_ptr<parameter>>::const_iterator end() const;
    };
}
```

The following creates a `parameter` that can validate an array of chars. It defaults to an array with two elements (`200` and `201`). If an array is loaded, all its elements are validated with the last `sepia::char_parameter` (`202`):

```cpp
auto parameter = sepia::make_unique<sepia::array_parameter>(
   sepia::make_unique<sepia::char_parameter>(200),
   sepia::make_unique<sepia::char_parameter>(201), 
   sepia::make_unique<sepia::char_parameter>(202)
);
```

`array_parameter` does not constrain the number of elements in the array, only their type.

## sepia::boolean_parameter

`sepia::boolean_parameter` is a boolean parameter with a default value.

```cpp
namespace sepia {
    class boolean_parameter : public parameter {
        public:
        boolean_parameter(bool value);
    };
}
```

- `value` is the default value for the parameter.


## sepia::number_parameter

`sepia::number_parameter` represents a number parameter with a minimum and maximum value.

```cpp
namespace sepia {
    class number_parameter : public parameter {
        public:
        number_parameter(double value, double minimum, double maximum, bool is_integer);
    };
}
```

- `value` is the default value.
- `minimum` is the smallest valid value. `load` will throw if a smaller value is given. The default value is checked as well.
- `maximum` is larger than the largest valid value. `load` will throw if a larger or equal value is given. The default value is checked as well.
- `is_integer` determines wether the value must be an integer.

## sepia::char_parameter

`sepia::char_parameter` is a specialised `sepia::number_parameter` with `0` as `minimum`, `256` as `maximum` and `true` as `is_integer`.

```cpp
namespace sepia {
    class char_parameter : public number_parameter {
        public:
        char_parameter(double value);
    };
}
```

- `value` is the default value for the parameter.

## sepia::string_parameter

`sepia::string_parameter` validates a JSON string.

```cpp
namespace sepia {
    class string_parameter : public parameter {
        public:
        string_parameter(const std::string& value);
    };
}
```

- `value` is the default value for the parameter.

## sepia::enum_parameter

`sepia::enum_parameter` checks wether a JSON string is within a set of values.

```cpp
namespace sepia {
    class enum_parameter : public string_parameter {
        public:
        enum_parameter(const std::string& value, const std::unordered_set<std::string>& available_values);
    };
}
```

- `value` is the default value.
- `available_values` is a set of acceptable values. `load` will throw if the given value is not in this set. The default value is checked as well.

## sepia::unvalidated_parameter

`sepia::unvalidated_parameter` holds either a JSON stream or a unique pointer to a `parameter`.
```cpp
namespace sepia {
    class unvalidated_parameter {
        public:
        unvalidated_parameter(std::unique_ptr<std::istream> json_stream);
        unvalidated_parameter(std::unique_ptr<parameter> parameter);

        /// is_json_stream returns true if the object was constructed as a stream.
        virtual bool is_json_stream() const

        /// to_json_stream returns the provided json_stream.
        /// An error is thrown if the object was constructed with a parameter.
        virtual std::istream& to_json_stream();

        /// to_parameter returns the provided parameter.
        /// An error is thrown if the object was constructed with a stream.
        virtual const parameter& to_parameter() const;
    };
}
```

- `json_stream` contains the JSON data to be parsed and validated.
- `parameter` is the parameter subset to be held.