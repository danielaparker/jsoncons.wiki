### Event handler methods

    void begin_json()

    void end_json()

    void begin_object()

    void end_object()

    void begin_array()

    void end_array()

    void name(const std::string& name)

    void value(const std::string& value)

    void value(double value)

    void value(long long value)

    void value(unsigned long long value)

    void value(bool value)

    void null()

### Accessors

    void swap_root(json& val)
