## Constructing a json value

### From a string

    std::string input = "{\"first_name\":\"Jane\",\"last_name\":\"Roe\",\"events_attended\":10}";

    json val = json::parse_string(input);

    std::cout << val << std::endl;

The output is

    {"events_attended":10,"first_name":"Jane","last_name":"Roe"}

### From a file