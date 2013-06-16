The jsoncons library implements C++ classes for the construction of [JavaScript Object Notation](http://www.json.org) (JSON). 

The library is header-only: it consists solely of header files containing templates and inline functions, and requires no separately-compiled library binaries when linking. It has no dependence on other libraries.

To install the jsoncons library, download the zip file, unpack the release, under `src` find the directory `jsoncons`, and copy it to your `include` directory.

All jsoncons classes and functions are in namespace `jsoncons`.

### Classes

[[json]]

[[json_stream_writer]]

[[output_format]]

### Example

    #include <string>
    #include "jsoncons/json.hpp"

    using jsoncons::json;

    std::string input = "{\"city\":\"Toronto\", \"number\":100.5}";
    json o = json::parse_string(input);

    double val = o["number"].as_double();  