1. We can set TOS to DSCP (0x12) -> Instructs router on how to handle any datagram.
Usage : setsockopt(fd, IPPROTO_IP, ...)

2. Recursive template example

`#include<iostream>`
`namespace learn_templates`
`{`
  `template<typename E, E... Args> struct Test;`
  `/*Base case specialization. Return false when no args are provided*/`
  `template<typename E> struct Test<E>`
  `{`
    `static bool test(const E val) {return false;}`
  `};`
  `template<typename E, E e, E... Args> struct Test<E, e, Args...>`
  `{`
    `static bool test(const E val) {return e == val ? true : Test<E, Args...>::test(val);}`
  `};`
`}`

`using namespace std;`
`int main()`
`{`
    `enum class Color {Red, Green, Blue};`
    `using namespace learn_templates;`

    `bool isRed = Test<Color, Color::Red, Color::Blue, Color::Green>::test(Color::Red);`
    `bool isYellow = Test<Color, Color::Red, Color::Blue, Color::Green>::test(static_cast<Color>(3));`

    `cout<<isRed<<endl;`
    `cout<<isYellow<<endl;`
`}`