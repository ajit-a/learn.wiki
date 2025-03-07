1. We can set TOS to DSCP (0x12) -> Instructs router on how to handle any datagram.
Usage : `setsockopt(fd, IPPROTO_IP, ...)`

2. Recursive template example

```#include<iostream>
namespace learn_templates
{
    template<typename E, E... Args> struct Test;
    /*Base case specialization. Return false when no args are provided*/
    template<typename E> struct Test<E>
    {
        static bool test(const E val) {return false;}
    };
    template<typename E, E e, E... Args> struct Test<E, e, Args...>
    {
        static bool test(const E val) {return e == val ? true : Test<E, Args...>::test(val);}
    };
}

using namespace std;
int main()
{
    enum class Color {Red, Green, Blue};
    using namespace learn_templates;
    bool isRed = Test<Color, Color::Red, Color::Blue, Color::Green>::test(Color::Red);
    bool isYellow = Test<Color, Color::Red, Color::Blue, Color::Green>::test(static_cast<Color>(3));
    
    cout<<isRed<<endl;
    cout<<isYellow<<endl;
}
```

3. Example using template to void multple get/set functions
```
#include<iostream>

#define MEMBER_ATTR(type, varName, dflt) \
    public:\
        void set_##varName(detail::traits<type>::passing_type value)\
        {\
            varName##_ = value;\
        }\
        detail::traits<type>::return_type get_##varName()\
        {\
            static type dflt_{dflt}; \
            /*Here we can check if the value is actually set or not and decide to return default or not*/ \
            return varName##_;\
        }\
    private: \
        type varName##_
    
namespace detail
{
    template<typename T> struct traits
    {
        typedef const T passing_type;
        typedef T return_type;
        typedef T& ref_type;
    };
    template<> struct traits<std::string>
    {
        typedef std::string& ref_type;
        typedef const std::string& passing_type;
        typedef const std::string& return_type;
    };
}
class MyClass
{
    public:
        MEMBER_ATTR(int, age, 0);
        //STR_MEMBER_ATTR(name, "Ajit");
    private:
        int age;
        std::string name;
};

int main()
{
    MyClass obj;
    obj.set_age(20);
    std::cout<<obj.get_age()<<std::endl;
    return 0;
}
```

4. We can also have a provision for layout using CONFIGURE_SLOT