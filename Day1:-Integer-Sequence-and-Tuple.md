Today, I've decided to start ramping up things about c++ template, not only because they are super useful for writing clean and powerful code, but also becaue we love meta-programming. 

```c++
template<unsigned ... Ts>
struct integral_sequence{
    constexpr static size_t size = sizeof...(Ts);
};
```

In c++ meta programming, `integral_sequence` is frequently used as an infrastructure template for unpacking tuples. For example, you would need it to implement `std::apply`.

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
struct __succ_IMPL__<integral_sequence<I1...>> {
    using type = integral_sequence<I1..., integral_sequence<I1...>::size>;
};

template<unsigned N>
struct _make_integral_sequence_IMPL{
    using type = typename __succ_IMPL__<typename _make_integral_sequence_IMPL<N-1>::type>::type;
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
```c++
template<unsigned N>
struct __make_integral_sequence{
    using type = typename __concatenate__<typename __make_integral_sequence<N/2>::type, typename __make_integral_sequence<N-N/2>::type>::type;
};

template<unsigned N>
using make_integral_sequence = typename __make_integral_sequence<N>::type;
```

As I mentioned before, `make_integeral_sequence` is often used to unpack variadic types like std tuple. To further ramp up, let's implement our own tuple in 10 minutes. 
Basically, tuple is a fixed-sized container of items of different types.
```c++
    tuple<int, double,  char const*> dummyTuple = make_tuple(1, 0.1, "hi");
```
In the case above, dummyTuple is a container where the first item is integer 1, the second item is double 0.1 and the third item is a c string "hi". I would like to first implement my own tuple struct and then some util functions like `make_tuple`.

There are plenty of ways to implement tuple that you can think of. For example, recursively template struct or variadic template struct could both work. 

The most intuitive implementation, in my opinion, is variadic inheritance. Tuple is broken into small pieces, each of which contains one element.
```c++
template<class ...Types>
struct tuple:public Types... {
}
```
Most of people(including me) will first come up with implementation like this in their heads. This will not work and there are 2 reasons. First of all, primitives cannot be inherited. Second, a struct cannot inherit from the same type more than once, which means tuple<int, int, int> will not work at all. 

Variadic inheritance is on the right track. How do we change the struct above so that it can satisfy what we want? How do we make two items of the same type to be actually different types? This is related to what we have already achieved above.
Use `make_integeral_sequence` to add indices. That's super easy, right?
```c++
template<unsigned INDEX, typename Type>
struct myTupleUnit
{
protected:
    Type data_;
    myTupleUnit(Type&& data):data_(std::forward<Type>(data)) {
    }
};
```
I've just randomly named this helper struct as `myTupleUnit`. Apology to snake_case_fans. As you can see, now int item will not be considered the same as another item if and only if they are at the different indices in the tuple.

```c++
template<typename N, typename ...B>
struct myTupleImpl;

template<unsigned ...INDICES, typename ...Args>
struct myTupleImpl<integral_sequence<INDICES...>, Args...>:  public myTupleUnit<INDICES, Args> ...
{
    myTupleImpl(Args&&... arguments): myTupleUnit<INDICES, Args>(std::forward<Args>(arguments))... {

    }
};
```

`myTupleImpl` is the implementation struct of tuple, whose template takes an integral_sequence and list of argument types. Size of Indices pack needs to be the same as the size of args pack. 

```c++
template<typename ...Arg2>
struct tuple : public myTupleImpl<make_integral_sequence<sizeof...(Arg2)>, Arg2...> {
    using myTupleImpl<make_integral_sequence<sizeof...(Arg2)>, Arg2...>::myTupleImpl;
};
```
The tuple, whose template only takes a list of argument types, is simple as this. As we saw above, make_integral_sequence will generate a N-sized list of increasing sequence starting from 0. 
```c++
template<typename ...Args>
constexpr tuple<std::decay_t<Args>...> make_tuple(Args&&... args) {
    return tuple<std::decay_t<Args>...>(std::forward<Args>(args)...);
}
```
`make_tuple` is just one line of code! 

There are also some utils we might need.

```c++
template<unsigned D, typename E>
struct getType;

template<unsigned N, typename Arg1, typename ...Arg2>
struct getType<N, tuple<Arg1, Arg2...>>
{
    using type = typename getType<N-1, tuple<Arg2...>>::type;
};

template<typename Arg1, typename ...Arg2>
struct getType<0, tuple<Arg1, Arg2...>>
{
    using type = Arg1;
};
```
getType will return the type at index N in compile time. Using getType, we can actually implement the method that gets the data of the tuple given an index.
```c++
template<unsigned N, typename Tuple, typename DTuple = std::decay_t<Tuple>>
const typename getType<N, DTuple>::type& get(Tuple && tuple) {
    using type =  getType<N, DTuple>::type;
    using unit = myTupleUnit<N, type>;
    return static_cast<unit>(tuple).data_;
}
```
This code barely works... I was drunk while implementing. Now, let's wake up and wonder why. 
First of all, the implementation above only works when tuple is created on rvalue reference. In other words, the code below will not work as b is const lvalue reference.
```C++
    int a = 0;
    const int &b =a;
    auto dummyTuple = make_tuple(b, 0.1, "hi");
    static_assert(std::is_same_v<getType<2, decltype(dummyTuple)>::type, char const *>);
    std::cout << get<1>(dummyTuple) << std::endl;
```
Let's review the constructor of tuple impl, the method signature is `myTupleImpl(Args&&... arguments)`. Ahhh, since Args are known in defining the class, it will always take the rvalue reference, which is why we can't pass in lvalue reference. 
Let us fix that.
```c++
template<unsigned INDEX, typename Type>
struct myTupleUnit
{
    Type data_;
    template<class Arg>
    myTupleUnit(Arg&& data):data_(std::forward<Arg>(data)) {
    }
};

template<typename N, typename ...B>
struct myTupleImpl;

template<unsigned ...INDICES, typename ...Args>
struct myTupleImpl<integral_sequence<INDICES...>, Args...>:  public myTupleUnit<INDICES, Args> ...
{
    template<typename ...CsctArgs>
    myTupleImpl(CsctArgs&&... arguments): myTupleUnit<INDICES, Args>(std::forward<CsctArgs>(arguments))... {

    }
};
```
Now, does it look good? 
Before answering that question, let's see this
```c++
    static_assert(std::is_constructible_v<tuple<int, double, char const*>, int, double, int>);
```

Do you think this static_assert will pass? Can we create such a tuple with int, double and int? No we can't because we can't create a c string by int! 

However, this compiles.

Is the compiler fucking lying to me??

Now, check the constructor signature of myTupleImpl. It's taking a variadic list of template arguments, which basically mean that is_constructible_v returns true for literally everything because what is_constructible_v does is only checking if the declaration exists. We can even do this below and it still compiles! Hmmmmm...

```c++
static_assert(std::is_constructible_v<tuple<int, double, char const*>,
 tuple<int, int, bool>, tuple<tuple<tuple<int>>>>);
//this still compiles... 
```
Now, how do we make the compiler tell the truth? 

``` C++
template<unsigned INDEX, typename Type>
struct myTupleUnit
{
    Type data_;
    template<class Arg, std::enable_if_t<std::is_constructible<Type, Arg>::value, bool> = true>
    myTupleUnit(Arg&& data):data_(std::forward<Arg>(data)) {
        static_assert(std::is_same<std::decay_t<Arg>, Type>::value);
    }
};

template<typename N, typename ...B>
struct myTupleImpl;

template<unsigned ...INDICES, typename ...Args>
struct myTupleImpl<integral_sequence<INDICES...>, Args...>:  public myTupleUnit<INDICES, Args> ...
{
    template<typename ...CsctArgs, std::enable_if_t<(std::is_constructible<myTupleUnit<INDICES, Args>, CsctArgs>::value && ...), bool> = true>
    myTupleImpl(CsctArgs&&... arguments): myTupleUnit<INDICES, Args>(std::forward<CsctArgs>(arguments))... {

    }
};

```

Adding SFINAE to the template would actually empower the declaration to detect if the constructor can be initialized. Previously anything can hit the declaration of myTupleImpl, and now only the arguments that can be used to construct its parent classes do.