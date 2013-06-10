The `json` class is an instantiation of the `basic_json` class template that uses char as the character type.

### Member functions

    explicit basic_json()
Constructs an empty json object

### Example

    #include <string>
    #include "jsoncons/json.hpp"

    using jsoncons::json;

    std::string input = "{\"city\":\"Toronto\", \"number\":100.5}";

    json o = json::parse(input);

    double val = o["number"].as_double();  