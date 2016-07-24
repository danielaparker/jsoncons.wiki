```c++
    jsoncons::ojson

    typedef basic_json<char,
                       JsonTraits = ojson_traits<char>,
                       Allocator = std::allocator<char>> json
```
The `ojson` class is an instantiation of the `basic_json` class template that uses `char` as the character type. The supplied `JsonTraits` template parameter keeps object members in their original order. The `jsoncons` library will always rebind the supplied allocator from the template parameter to internal data structures.

### Header

    #include "jsoncons/json.hpp"

## Examples
```c++
    ojson o = ojson::parse(R"(
    {
        "street_number" : "100",
        "street_name" : "Queen St W",
        "city" : "Toronto",
        "postal_code" : "M5H 2N2"
    }
    )");

    std::cout << pretty_print(o) << std::endl;
```
The output is
```json
    {
        "street_number": "100",
        "street_name": "Queen St W",
        "city": "Toronto",
        "postal_code": "M5H 2N2"
    }
```

```c++

    auto it = o.find("postal_code");
    o.set(it,"province","Ontario");

    std::cout << pretty_print(o) << std::endl;
```
The output is
```json
    {
        "street_number": "100",
        "street_name": "Queen St W",
        "city": "Toronto",
        "province": "Ontario",
        "postal_code": "M5H 2N2"
    }
```