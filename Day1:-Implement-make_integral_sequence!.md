Today, I've decided to start ramping up things about c++ template, not only because they are super useful for writing clean and powerful code, but also I love meta-programming. 

```c++
template<unsigned ... Ts>
struct integral_sequence{
    constexpr static size_t size = sizeof...(Ts);
};
```