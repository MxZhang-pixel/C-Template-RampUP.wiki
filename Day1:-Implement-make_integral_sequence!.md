Today, I've decided to start ramping up things about c++ template, not only because they are super useful for writing clean and powerful code, but also I love meta-programming. 

```c++
template<unsigned ... Ts>
struct integral_sequence{
    constexpr static size_t size = sizeof...(Ts);
};
```

In c++ meta programming, `integral_sequence` is frequently used as an infrastructure template for tuple decomposition. For example, you would need it to implement `std::apply`.

`make_integral_sequence` is used to create `integral_sequence` with a variadic size-N list of increasing integers where N is a template input in `make_integral_sequence`. For example, the following two templates are the same.

```c++
static_assert(std::is_same_v<make_integral_sequence<5>, integral_sequence<0,1,2,3,4>>); 
```

The most CS educated intuition is recursion. To implement this idea, we start off building a base case.

```c++
template<>
struct _make_integral_sequence_IMPL<0> {
    using type = integral_sequence<>;
};
```
And then the non-base case
```c++
template<unsigned ... I1>
struct __concatenate_IMPL__<integral_sequence<I1...>> {
    using type = integral_sequence<I1..., integral_sequence<I1...>::size>;
};

template<unsigned N>
struct _make_integral_sequence_IMPL{
    using type = typename __concatenate_IMPL__<typename _make_integral_sequence_IMPL<N-1>::type>::type;
};
```
Then the actual interface
```c++
template<unsigned N>
using make_integral_sequence = typename _make_integral_sequence_IMPL<N>::type;
```
Have a good day! Will introduce another more efficient solution soon.