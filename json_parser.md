### Member functions

    template <class StreamListener>
    void parse(std::istream& is, StreamListener& handler)
Reports JSON related events for JSON objects, arrays, object members and array elements to a stream listener, such as a [[json_stream_listener]].