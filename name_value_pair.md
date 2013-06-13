The name_value_pair class is an instantiation of the basic_name_value_pair class template that uses char as the character type.

### Header

    #include "jsoncons/json.h"

### Constructors

    name_value_pair()

    name_value_pair(const std::string& name, const json& value)

    name_value_pair(std::string&& name, json&& value)


### Property access

    const std::string& name() const

    const json& value() const


