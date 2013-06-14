The name_value_pair class is an instantiation of the basic_name_value_pair class template that uses char as the character type.

### Header

    #include "jsoncons/json.h"

### Constructors

    name_value_pair()
Constructs a `name_value_pair` object with its elements value-initialized

    name_value_pair(const std::string& name, const json& value)

    name_value_pair(std::string&& name, json&& value)

    name_value_pair(const name_value_pair& nv)
Copies the contents of `nv`.

    name_value_pair(name_value_pair&& val)
Acquires the contents of `nv`.

### Assignment

    name_value_pair& operator=(name_value_pair rhs)
Supports copy and move assignment

    void swap(name_value_pair& o) throw()

### Property access

    const std::string& name() const

    const json& value() const

