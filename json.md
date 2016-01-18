    jsoncons::json

    typedef basic_json<char,std::allocator<void>> json

The `json` class is an instantiation of the `basic_json` class template that uses `char` as the character type
and `std::allocator<void>` as the allocator type. The allocator type is used to supply an allocator for dynamically allocated, 
fixed size small objects in the `json` container, the `json` container will rebind it as necessary. The allocator type
is not used for structures including vectors and strings that use large or variable amounts of memory, 
these always use the default allocators.

### Header

    #include "jsoncons/json.hpp"

### Member types

    member_type

[member_type](json_member_type) stores a name and a json value

    any
[any](json%20any) can contain any value that supports copy construction and assignment.

    null_type
An alias for `jsoncons::null_type`

    object
Object type

    array
Array type

    object_iterator
A bidirectional iterator to `json::member_type`
