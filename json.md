The `json` class is an instantiation of the `basic_json` class template that uses char as the character type.

### Constructors

    explicit json()
Constructs an empty json object

    json(const json& val);
Constructs a copy of val

    json(json&& val);
Acquires the contents of val, leaving val a null value

    explicit json(nullptr_t)
Constructs a json null value