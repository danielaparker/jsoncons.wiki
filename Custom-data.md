    #include "jsoncons/json.hpp"
    #include <boost/numeric/ublas/matrix.hpp>

    using jsoncons::json;
    using boost::numeric::ublas::matrix;

### Storing and serializing a boost matrix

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

    json obj(json::an_object);
    matrix<double> A(2,2);
    A(0,0) = 1;
    A(0,1) = 2;
    A(1,0) = 3;
    A(1,1) = 4;

    obj.set_custom("mydata",A);

    std::cout << pretty_print(obj) << std::endl;

    matrix<double>& B = obj["mydata"].get_custom<matrix<double>>();

    for (size_t i = 0; i < B.size1(); ++i)
    {
        for (size_t j = 0; j < B.size2(); ++j)
        {
            B(i,j) += 1;
        }
    }

    std::cout << pretty_print(obj) << std::endl;

The output is

    {"mydata":[[1,2],[3,4]]}

    {
        "mydata":
        [
            [2,3],
            [4,5]
        ]
    }