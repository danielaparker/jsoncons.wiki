The `proxy` class wraps a reference to a json object and a reference to a member name, returned by `operator[](const std::string& name)`.

### Capacity

    size_t size() const

    bool is_empty() const

### Element access

    bool is_null() const

    bool has_member(const std::string& name) const

    std::string as_string() const

    bool as_bool() const

    double as_double() const

    int as_int() const

    unsigned int as_uint() const

    long long as_longlong() const

    unsigned long long as_ulonglong() const

    json& operator[](size_t i)

    const json& operator[](size_t i) const

    proxy operator[](const std::string& name)
    const proxy operator[](const std::string& name) const
If `name` matches the name of a member in the json object, returns a [[proxy]] object to its mapped value.

### Assignment

    proxy& operator=(const json& val)

    operator json&()

    operator const json&() const

### Mutators

    void set_member(const std::string& k, const json& val)
    void set_member(std::string&& k, json&& val)
Inserts a new member into a json object.

    void push_back(const json& value)

    void push_back(json&& value)


### Serialization

    std::string to_string() const
