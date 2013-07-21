When parsing JSON text with [[json_reader]], if you need to implement
cutomized error handling, you must implement this pure virtual class
and pass it in the constructor of [[json_reader]]. The `read` method 
will then report all warnings and errors through this interface.

### Header

    #include "jsoncons/error_handler.hpp"

### Destructor

    virtual ~error_handler()

### Member functions

    virtual void warning(const std::string& message,
                         const parsing_context& context) throw (json_parse_exception) = 0
Receive notification of a warning. 

    virtual void content_error(const std::string& message,
                               const parsing_context& context) throw (json_parse_exception) = 0
Receive notification of a content error, possibly recoverable. 
    
    virtual void fatal_error(const std::string& message,
                             const parsing_context& context) throw (json_parse_exception) = 0
Receive notification of a well-formedness error, never recoverable. 