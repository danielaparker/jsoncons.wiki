```c++
jsoncons::json

template <class Json, class T, class Enable=void>
struct json_type_traits
{
    typedef typename Json::char_type char_type;

    static const bool is_assignable = false;

    static bool is(const Json&)
    {
        return false;
    }

    static T as(const Json& rhs);

    static void assign(Json& lhs, T rhs);
};
```

# Specializations

`T`|`is<T>`|`as<T>`|Assignable from `T`
--------|-----------|--------------|---
`const char_type*`|`true` if string, otherwise `false`|as `const char_type*`|<em>&#x2713;</em>
