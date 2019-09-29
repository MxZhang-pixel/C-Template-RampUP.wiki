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

The solution requires `O(N)` compile time and zero runtime. Can we do `O(lgN)`? Absolutely, the most cs educated intuition is recursion in the middle!

We start off writing the base cases. With N = 0 and N = 1.

```c++
template<>
struct __make_integral_sequence<0> {
    using type = integral_sequence<>;
};

template<>
struct __make_integral_sequence<1> {
    using type = integral_sequence<0>;
};
```

And then the helper function to concatenate two integral sequences.

```c++
template<typename _Ty1, typename _Ty2> struct __concatenate__;

template<unsigned ... I1, unsigned ... I2>
struct __concatenate__<integral_sequence<I1...>, integral_sequence<I2...>> {
    using type = integral_sequence<I1..., (sizeof...(I1)+I2)...>;
};
```

And then the non-base cases and final interface for cleanness.
```
template<unsigned N>
struct __make_integral_sequence{
    using type = typename __concatenate__<typename __make_integral_sequence<N/2>::type, typename __make_integral_sequence<N-N/2>::type>::type;
};

template<unsigned N>
using make_integral_sequence = typename __make_integral_sequence<N>::type;
```