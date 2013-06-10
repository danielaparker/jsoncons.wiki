The `json` class is an instantiation of the `basic_json` class template that uses char as the character type.

### Member functions

    explicit basic_json()
Constructs an empty json object
    json o = json::parse(input);

    double val = o["number"].as_double();  