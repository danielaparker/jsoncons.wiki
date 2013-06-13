The jsoncons library implements C++ classes for the construction of 
[JavaScript Object Notation](http:://www.json.org). 

[JavaScript Object Notation](http:://www.json.org)

The library is header-only: it consists solely of header files containing templates and inline functions, and requires no separately-compiled library binaries when linking. It has no dependence on other libraries.

### Classes

[[json]]

[[name_value_pair]]

[[output_format]]

### Example

    #include <string>
    #include "jsoncons/json.hpp"

    using jsoncons::json;

    std::string input = "{\"city\":\"Toronto\", \"number\":100.5}";
    json o = json::parse(input);

    double val = o["number"].as_double();  