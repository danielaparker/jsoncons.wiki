    #include "jsoncons/json.hpp"
    #include <boost/numeric/ublas/matrix.hpp>

    using jsoncons::json;
    using jsoncons::pretty_print;
    using boost::numeric::ublas::matrix;

### Storing and serializing a boost matrix

You may want to store a custom data type such as a boost matrix in a `json` object, and then access it. You can do so with the `insert_custom_member` and `get_custom` methods, like this:

    json obj(json::an_object);

    matrix<double> A(2,2);
    A(0,0) = 1;
    A(0,1) = 2;
    A(1,0) = 3;
    A(1,1) = 4;

    obj.insert_custom_member("mydata",A);

    matrix<double>& B = obj["mydata"].get_custom<matrix<double>>();
    B(0,0) = 5;

Note that `B` is a reference to the matrix data in the `json` object, and changes to `B` will be reflected in the `json` object (but not in `A`.)

By default, if you write the json object to a stream

    std::cout << obj << std::endl;

the output is

    {"mydata":null}

You can, however, add a specialization to the free standing function `serialize` in the `jsoncons` namespace, like this:

    namespace jsoncons
    {
        void serialize(json_out_stream& os, 
                       const matrix<double>& A)
        {
            os.begin_array();
            for (size_t i = 0; i < A.size1(); ++i)
            {
                os.begin_array();
                for (size_t j = 0; j < A.size2(); ++j)
                {
                    os.value(A(i,j));
                }
                os.end_array();
            }
            os.end_array();
        }
    }

Now when you write the json object to the stream, the output is

    {"mydata":[[5,2],[3,4]]}

or with pretty printing

    std::cout << pretty_print(obj) << std::endl;

the output becomes    

    {
        "mydata":
        [
            [5,2],
            [3,4]
        ]
    }