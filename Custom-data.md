    #include "jsoncons/json.hpp"
    #include <boost/numeric/ublas/matrix.hpp>

    using jsoncons::json;
    using jsoncons::pretty_print;
    using boost::numeric::ublas::matrix;

### Inserting a boost matrix into a json object

You may want to insert a custom data type such as a boost matrix into a `json` object, and later access it
by name. You can do so with the `set_custom_value` and `custom_value` methods, like this:

    json obj(json::an_object);

    matrix<double> A(2,2);
    A(0,0) = 1;
    A(0,1) = 2;
    A(1,0) = 3;
    A(1,1) = 4;

    obj.set_custom_value("mydata",A);

    matrix<double>& B = obj["mydata"].custom_value<matrix<double>>();
    B(0,0) = 5;

Note that `B` is a reference to the matrix data in the `json` object, and changes to `B` will be reflected in the `json` object (but not in `A`.)

By default, if you write the json object to a stream

    std::cout << obj << std::endl;

the output is

    {"mydata":null}

You can, however, add a specialization to the template class `custom_serialization` in the `jsoncons` namespace, like this:

    namespace jsoncons {

    template<>
    struct custom_serialization<char, matrix<double>>
    {
        static void serialize(json_out_stream& os,
                              const matrix<double>& A)
        {
            os.begin_array();
            for (size_t i = 0; i < A.size1(); ++i)
            {
                os.begin_array();
                for (size_t j = 0; j < A.size2(); ++j)
                {
                    os.value(A(i, j));
                }
                os.end_array();
            }
            os.end_array();
        }
    };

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

### Adding a boost matrix to a json array

You may also want to add a custom data type to a `json` array. You can do this with the `add_custom_value' method.

    json arr(json::an_array);
    matrix<double> A(2,2);
    A(0,0) = 1;
    A(0,1) = 2;
    A(1,0) = 3;
    A(1,1) = 4;
    matrix<double> B(2,2);
    B(0,0) = 5;
    B(0,1) = 6;
    B(1,0) = 7;
    B(1,1) = 8;

    arr.add_custom_value(A);
    arr.add_custom_value(B);

    std::cout << pretty_print(arr) << std::endl;

The output is

    [
        [
            [1,2],
            [3,4]
        ],
        [
            [5,6],
            [7,8]
        ]
    ]