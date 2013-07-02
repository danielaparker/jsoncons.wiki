The `json_serializer` class is an instantiation of the `basic_json_serializer` class template that uses char as the character type.

### Header

    #include "jsoncons/json_serializer.hpp"

### Implemented interfaces

[[json_out_stream]]

### Constructors

    basic_json_serializer(std::ostream& os)

    basic_json_serializer(std::ostream& os, const output_format& format)

### Destructor

    virtual ~json_serializer()

### Event handler methods

    virtual void begin_object()

    virtual void end_object()

    virtual void begin_array()

    virtual void end_array()

    virtual void name(const std::string& name)

    virtual void value(const std::string& value)

    virtual void value(double value)

    virtual void value(long long value)

    virtual void value(unsigned long long value)

    virtual void value(bool value)

    virtual void null_value()

    virtual void value(const custom_data& value)
