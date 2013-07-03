The jsoncons library implements C++ classes for the construction of [JavaScript Object Notation](http://www.json.org) (JSON). 

The library is header-only: it consists solely of header files containing templates and inline functions, and requires no separately-compiled library binaries when linking. It has no dependence on other libraries.

To install the jsoncons library, download the zip file, unpack the release, under `src` find the directory `jsoncons`, and copy it to your `include` directory.

All jsoncons classes and functions are in namespace `jsoncons`.

### Features

* Implements parsing and serializing JSON text in UTF-8
* Supports event based JSON parsing and serializing with user defined stream listeners and writers
* Uses the standard C++ input/output streams library
* Supports optional escaping of the solidus (`/`) character
* Supports `Nan`, `Inf` and `-Inf` replacement
* Supports optional escaping of non-ascii UTF-8 octets
* Accepts and ignores single line comments that start with `//`, and multi line comments that start with `/*` and end with `*/`
* Supports reading multiple json objects from a stream

### Tutorial

[[Basics]]

[[Custom data]]

### Classes

[[json]]

[[json_serializer]]

[[output_format]]

[[json_reader]]

[[json_deserializer]]

### Examples

    #include <string>
    #include "jsoncons/json.hpp"

    using jsoncons::json;

    std::string input = "{\"city\":\"Toronto\", \"number\":100.5}";
    json o = json::parse_string(input);

    double val = o["number"].as_double();  

### Reading multiple JSON objects from a stream

    std::string in = "{\"a\": 1, \"b\": 2, \"c\": 3}{\"a\": 4, \"b\": 5, \"c\": 6}";
    std::istringstream is(in);

    jsoncons::json_deserializer handler;
    json_reader reader(is,handler);

    bool done = false;
    while (!done)
    {
        reader.read();
        if (reader.eof())
        {
            done = true;
        }
        else
        {
            json val;
            handler.swap_root(val);
            std::cout << val << std::endl;
        }
    }

The output is

    {"a":1,"b":2,"c":3}
    {"a":4,"b":5,"c":6}
