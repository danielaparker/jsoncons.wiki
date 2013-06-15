The `json_serializer` class is an instantiation of the `basic_json_serializer` class template that uses char as the character type.

### Constructors

    json_serializer(std::ostream& os)

    json_serializer(std::ostream& os, output_format format)

### Member functions

    void begin_member(const char* name, size_t length)

    void end_member()

    void begin_element()

    void end_element()

    void value(const char* value, size_t length)

    void value(double value)

    void value(long long value)

    void value(unsigned long long value)

    void value(bool value)

    void null()

    void begin_object()

    void end_object()

    void begin_array()

    void end_array()