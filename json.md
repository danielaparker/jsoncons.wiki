[[File:wiki.png|right|Wikipedia encyclopedia]]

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

    json(double val);
Constructs a `double` value

    json(longlong_type val);
Constructs a `integer` value

    json(ulonglong_type val);
Constructs a `unsigned integer` value

    json(const std::basic_string<Char>& val);
Constructs a `string` value

    json(bool val);
Constructs a `true` or `false` value