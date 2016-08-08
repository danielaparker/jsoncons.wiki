```c++
jsoncons::json

template <class Json, class T, class Enable=void>
struct json_type_traits
{
    typedef typename Json::char_type char_type;
    typedef typename Json::object object;
    typedef typename Json::array array;

    static const bool is_assignable = false;

    static bool is(const Json&)
    {
        return false;
    }

    static T as(const Json& rhs);

    static void assign(Json& lhs, T rhs);
};
```

## Specializations

`T`|`is<T>`|`as<T>`|Assignable from `T`
--------|-----------|--------------|---
`const char_type*`|`true` if string, otherwise `false`|as `const char_type*`|<em>&#x2713;</em>
`char_type*`|`true` if string, otherwise `false`|Compile-time error|<em>&#x2713;</em>
`char`|`true` if integer and value in range, otherwise `false`|integer cast to `char`|<em>&#x2713;</em>
`unsigned char`|`true` if integer and value in range, otherwise `false`|integer cast to `unsigned char`|<em>&#x2713;</em>
`signed char`|`true` if integer and value in range, otherwise `false`|integer cast to `signed char`|<em>&#x2713;</em>
`wchar_t`|`true` if integer and value in range, otherwise `false`|integer cast to `wchar_t`|<em>&#x2713;</em>
