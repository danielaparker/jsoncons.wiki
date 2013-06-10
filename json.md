The `json` class is an instantiation of the `basic_json` class template that uses char as the character type.

### Constructors

    explicit json()
Constructs an empty json object

    json(const json& val);
Constructs a copy of val

    json(json&& val);
Acquires the contents of val, leaving val a `null` value

    json(nullptr_t)
Constructs a `null` value

    basic_json(double val);
Constructs a `double` value

    basic_json(longlong_type val);
Constructs a `integer` value

    basic_json(ulonglong_type val);
Constructs a `unsigned integer` value

    basic_json(const std::basic_string<Char>& val);
Constructs a `string` value

    basic_json(bool val);
Constructs a `true` or `false` value