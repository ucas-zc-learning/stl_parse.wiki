traits编程技法很棒，适度弥补了C++语言本身的不足。STL只对迭代器加以规范，制定出iterator_traits这样的东西。SGI把这种技法进一步扩大到迭代器以外的世界，于是有了所谓的__type_traits。双底线前缀词意指这是SGI STL内部所用的东西，不在STL标准规范之内。  
iterator_traits负责萃取迭代器的特性，**__type_traits则负责萃取型别(type)的特性**。此处我们所关注的型别特性是指：这个型别是否具备non-trivial defalt ctor?是否具备 non-trivial copy ctor?是否具备non-trivial assignment operator?是否具备non-trivial dtor?如果答案是否定的，我们在对这个型别进行构造、析构、拷贝、赋值等操作时，就可以采用最有效率的措施(例如根本不调用身居高位，不谋实事的那些constructor, destructor)，而采用内存直接处理操作如malloc()、memcpy()等等，获得最高效率。这对于大规模而操作频繁的容器，有着显著的效率提升。  
定义于SGI`<type_traits.h>`中的__type_traits，提供了一种机制，允许针对不同的型别属性(type attributes)，在编译时期完成函数派送决定(function dispatch)。这对于撰写template很有帮助，例如，当我们准备对一个“元素型别未知”的数组执行copy操作时，如果我们能事先知道其元素型别是否有一个trivial copy constructor，便能够帮助我们决定是否可使用快速的`memcpy()`或`memmove()`。  
根据iterator_traits得来的经验，我们希望，程序之中可以这样运用__type_traits<T>，T代表任意型别：  
```
__type_traits<T>::has_trivial_default_constructor
__type_traits<T>::has_trivial_copy_constructor
__type_traits<T>::has_trivial_assignment_operator 
__type_traits<T>::has_trivial_destructor
__type_traits<T>::is_POD_type	                 // POD : Plain Old Data
```
我们希望上述式子响应我们“真”或“假”(以便我们决定采取什么策略)，但其结果不应该只是个bool值，应该是个有着真/假性质的"对象”，因为我们希望利用其响应结果来进行参数推导，而编译器只有面对class object形式的参数, 才会做参数推导。为此，上述式子应该传回这样的东西：  
```
struct __true_type { };
struct __false_type { };
```
这两个空白class没有任何成员，不会带来额外负担，却又能够标示真假，满足我们所需。  


