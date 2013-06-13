The output_format class is an instantiation of the basic_output_format class template that uses char as the character type.

### Header

    #include "jsoncons/json_serializer.hpp"

### Member constants

    default_indent
The default indent is 4

### Constructors

    output_format()

    output_format(bool indenting)

### Property access

    bool indenting() const

    size_t indent() const

    bool replace_nan() const

    bool replace_pos_inf() const

    bool replace_neg_inf() const

    std::string nan_replacement() const 

    std::string pos_inf_replacement() const 

    std::string neg_inf_replacement() const 

### Modifiers

    void indenting(bool value)

    void indent(size_t value)

    void replace_nan(bool replace)

    void replace_inf(bool replace)

    void replace_pos_inf(bool replace)

    void replace_neg_inf(bool replace)

    void nan_replacement(const std::string& replacement)

    void pos_inf_replacement(const std::string& replacement)

    void neg_inf_replacement(const std::string& replacement)