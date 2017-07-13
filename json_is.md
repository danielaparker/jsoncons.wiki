    template <class T>
    bool is() const noexcept
Returns `true` if the json value is the same as type `T` according to [json_type_traits](json_type_traits), `false` otherwise.  

    bool is<X> const noexcept 
Type `X` is integral: returns `true` if the json value is integral and within the range of the type `X`, `false` otherwise.  
Type `X` is floating point: returns `true` if the json value is floating point and within the range of the type `X`, `false` otherwise.  

    bool is<std::string> const noexcept 
Returns `true` if the json value is of string type, `false` otherwise.  

    bool is<bool> const noexcept 
Returns `true` if the json value is of boolean type, `false` otherwise.  

    bool is<json::null_type> const noexcept
Returns `true` if the json value is null, `false` otherwise.  

    bool is<json::object> const noexcept 
Returns `true` if the json value is an object, `false` otherwise.  

    bool is<json::array> const noexcept 
Returns `true` if the json value is an array, `false` otherwise.  

    bool is<X<T>> const noexcept
If the type `X` is not `std::basic_string` but otherwise satisfies [SequenceContainer](http://en.cppreference.com/w/cpp/concept/SequenceContainer), `is<X<T>>()` returns `true` if the json value is an array and each element is the "same as" type `T` according to [json_type_traits](json_type_traits), `false` otherwise.

    bool is<X<std::string,T>> const noexcept
If the type 'X' satisfies [AssociativeContainer](http://en.cppreference.com/w/cpp/concept/AssociativeContainer) or [UnorderedAssociativeContainer](http://en.cppreference.com/w/cpp/concept/UnorderedAssociativeContainer), `is<X<T>>()` returns `true` if the json value is an object and each mapped value is the "same as" `T` according to [json_type_traits](json_type_traits), `false` otherwise.
