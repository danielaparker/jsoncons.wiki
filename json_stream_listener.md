### Event handler methods

    void begin_json()

    void end_json()

    void begin_object()

    void end_object()

    void begin_array()

    void end_array()

    void name(std::string name)

    void value(std::string value)

    void value(double value)

    void value(long long value)

    void value(unsigned long long value)

    void value(bool value)

    void null()

    void comment(std::string str)

### Accessors

    void swap_root(json& val)
