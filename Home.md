[json](json)The jsoncons library implements C++ classes for the construction of JavaScript Object Notation (JSON). It is header based, consisting of template classes. It has no dependence on other libraries.

The `json` class is an instantiation of the `basic_json` class template that uses char as the character type.

Example

    #include <string>
    #include "jsoncons/json.hpp"

    using jsoncons::json;

    std::string input = "{\"city\":\"Toronto\", \"number\":100.5}";

    json o = json::parse(input);

    double val = o["number"].as_double();  
