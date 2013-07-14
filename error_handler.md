### Header

    #include "jsoncons/error_handler.hpp"

### Destructor

    virtual ~error_handler()

### Member functions

    virtual void warning(const json_parse_exception& e) throw (json_parse_exception) = 0
Receive notification of a warning. Information about the error is
passed in a [[json_parse_exception]].

    virtual void content_error(const json_parse_exception& e) throw (json_parse_exception) = 0
Receive notification of a content error, possibly recoverable. Information about the error is
passed in a [[json_parse_exception]].
    
    virtual void fatal_error(const json_parse_exception& e) throw (json_parse_exception) = 0
Receive notification of a well-formedness error, never recoverable. Information about the error is
passed in a [[json_parse_exception]].