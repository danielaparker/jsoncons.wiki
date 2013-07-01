    #include "jsoncons/json.hpp"
    #include <boost/numeric/ublas/matrix.hpp>

    using jsoncons::json;
    using jsoncons::data_wrapper;
    using boost::numeric::ublas::matrix;

### Storing and serializing a boost matrix

    namespace jsoncons
    {
        template <typename Char>
        std::basic_ostream<Char>& operator<<(std::basic_ostream<Char>& os, 
                                             const data_wrapper<Char,matrix<double>>& w)
        {
            const matrix<double>& A = w.data;

            os << '[';
            for (size_t i = 0; i < A.size1(); ++i)
            {
                if (i > 0)
                {
                    os << ',';
                }
                os << '[';
                for (size_t j = 0; j < A.size2(); ++j)
                {
                    if (j > 0)
                    {
                        os << ',';
                    }
                    os << A(i,j);
                }
                os << ']';
            }
            os << ']';
            return os;
        }
    }

    json obj(json::an_object);
    matrix<double> A(2,2);
    A(0,0) = 1;
    A(0,1) = 2;
    A(1,0) = 3;
    A(1,1) = 4;

    obj.set_userdata("mydata",A);

    std::cout << obj << std::endl;

    matrix<double>& B = obj["mydata"].get_userdata<matrix<double>>();

    for (size_t i = 0; i < B.size1(); ++i)
    {
        for (size_t j = 0; j < B.size2(); ++j)
        {
            B(i,j) += 1;
        }
    }

    std::cout << obj << std::endl;

The output is

    {"mydata":[[1,2],[3,4]]}
    {"mydata":[[2,3],[4,5]]}
