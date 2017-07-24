    static json parse(string_view_type s)
    static json parse(string_view_type s, 
                      parse_error_handler& err_handler)
Parses a string of JSON text and returns a json object or array value. 
Throws [parse_error](parse_error) if parsing fails.

    static json parse(std::istream& is)
    static json parse(std::istream& is, 
                      parse_error_handler& err_handler)
Parses an input stream of JSON text and returns a json object or array value. 
Throws [parse_error](parse_error) if parsing fails.

## Examples

Input example.json:

```json
{"File Format Options":{"Color Spaces":["sRGB","AdobeRGB","ProPhoto RGB"]}}
```

```c++
std::ifstream is("example.json");
json j = json::parse(is);

std::cout << pretty_print(j) << std::endl;
```

Output:

```json
{
    "File Format Options": {
        "Color Spaces": ["sRGB","AdobeRGB","ProPhoto RGB"]
    }
}
```
