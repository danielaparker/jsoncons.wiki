The `json_deserializer` class is an instantiation of the `basic_json_deserializer` class template that uses char as the character type.

### Header

    #include "jsoncons/json_deserializer.hpp"

### Implemented interfaces

[[json_in_stream]]

### Event handler methods

    virtual void begin_json()

    virtual void end_json()

    virtual void begin_object()

    virtual void end_object()

    virtual void begin_array()

    virtual void end_array()

    virtual void name(const std::basic_string<Char>& name)

    virtual void value(const std::basic_string<Char>& value)

    virtual void value(double value)

    virtual void value(long long value)

    virtual void value(unsigned long long value)

    virtual void value(bool value)

    virtual void null_value()

### Accessors

    void swap_root(basic_json<Char>& val)
