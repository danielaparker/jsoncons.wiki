The `json` class is an instantiation of the `basic_json` class template that uses char as the character type.

### Header

    #include "jsoncons/json.hpp"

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

    json(int val);
Constructs a `integer` value

    json(unsigned int val);
Constructs a `unsigned integer` value

    json(long val);
Constructs a `integer` value

    json(unsigned long val);
Constructs a `unsigned integer` value

    json(long long val);
Constructs a `integer` value

    json(unsigned long long val);
Constructs a `unsigned integer` value

    json(const std::basic_string<Char>& val);
Constructs a `string` value

    json(bool val);
Constructs a `true` or `false` value

    template <class InputIterator>
    json(InputIterator first, InputIterator last);

Constructs a json array with the elements in the range [first,last).

### Element access

    proxy<size_t> operator[](size_t i)
    const proxy<size_t> operator[](size_t i) const
Returns a proxy to the value at position i in a json object or array.

    proxy<std::string> operator[](std::string k)
    const proxy<std::string> operator[](std::string k) const
If k matches the key of an element in a json object, the function returns a proxy to its mapped value.

### Examples

### Example 1. Null value

    json obj;
    obj["field"] = json::null;
    std::cout << obj << std::endl;

The output is 

    {"field":null}

### Example 2. Array from std::vector

    std::vector<int> v;
    v.push_back(10);
    v.push_back(20);
    v.push_back(30);

    json arr(v.begin(),v.end());

    std::cout << arr << std::endl;

The output is 

    [10,20,30]