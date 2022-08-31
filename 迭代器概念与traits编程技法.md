**1.迭代器初识**  
STL的中心思想在于：**将数据容器(containers)和算法(algorithms)分开**，**彼此独立设计**，**最后再以一帖胶着剂将它们撮合在一起**。容器和算法的泛型化，从技术角度来看并不困难，C++的class templates和function templates可分别达成目标，而迭代器则扮演着胶合剂的重要角色。  
设计模式中，关于iterator的描述为：**一种能够顺序访问容器中每个元素的方法**，**使用该方法不能暴露容器内部的表达方式**。  
迭代器是一种行为类似指针的对象，而指针的各种行为中最常见也最重要的便是内容提领(dereference)和成员访问(member access)，因此，迭代器最重要的编程工作就是对operator*和operator->进行重载(overloading)工作。关于这一点，C++标准程序库有一个auto_ptr可供我们参考。这是一个用来包装原生指针(native pointer)的对象，声名狼藉的内存漏洞(memory leak)问题可藉此获得解决(其源码解析见：)。  
  
**2.迭代器所指型别**  
在算法中运用迭代器时，很可能会用到其相应型别(associated type)。什么是相应型别？迭代器所指之物的型别便是其一。假设算法中有必要声明一个变量，以“迭代器所指对象的型别”为型别，如何是好？毕竟C++只支持 sizeof()，并未支持typeof()！即便动用RTTI性质中的typeid()，获得的也只是型别名称，不能拿来做变量声明之用。  
解决办法是：利用function template的参数推导(argument deducation)机制。例如：  
```
template<class I, class T>
void func_impl(I iter, T t)
{
    T tmp;         // 这里解决了问题，T就是迭代器所指之物的型别
    ...            // 这里做原本func应该做的事情
}

template<class I>
void func(I iter)
{
    func_impl(iter, *iter);
}

```  
以func()为对外接口，却把实际操作全部置于func_impl()之中。由于func_impl()是一个function template，一旦被调用，编译器会自动进行template参数推导，于是导出型别T，顺利解决了问题。  
迭代器相应型别(associated types)不只是“迭代器所指对象的型别”一种而已。根据经验，最常用的相应型别有五种，然而并非任何情况下任何一种都可利用上述的template参数推导机制来取得，我们需要更全面的解法。  
  
**3.Traits编程技法**  
迭代器所指对象的型别，称为该迭代器的value type。上述的参数型别推导技巧虽然可用于value type，却非全面可用：万一value type必须用于函数的传回值，就束手无策了，毕竟**函数的“template参数推导机制”推而导之的只是参数**，**无法推导函数的回返值型别**。
声明内嵌型别是个好主意，像这样：  
```
template<class T>
struct my_iter {
    typedef T value_type;                        // 内嵌型别声明
    T *ptr;
    my_iter(T* _ptr = 0) : ptr(_ptr) {}
    T &operator* () const { return *ptr; }
};

template<class T>
typename I::value_type                           // 这一整行是func的回返值型别
func (I ite)
{
    return *ite;
}

my_iter<int> ite(new int(8));
std::cout<<func(ite)<<std::endl;                // 输出：8
```  
注意：**func()的回返型别必须加上关键词typename**，因为T是一个template参数，在它被编译器具现化之前，编译器对T一无所悉。  
看起来不错。但是有个隐晦的陷阱：并不是所有迭代器都是class type。原生指针就不是！如果不是class type，就无法为它定义内嵌型别（例如原生指针就没有自己定义的value_type）。  
即需要对上述的一般化概念针对特定情况（例如针对原生指针）做特殊化处理，template partial specialization可以做到。  
  
**3.1 Partial Specialization（偏特化）的意义**  
**大致的意义**是：如果class template拥有一个以上的template参数，我们可以针对其中某个（或数个，但非全部）template参数进行特化工作。换句话说，我们可以在泛化设计中提供一个特化版本（也就是将泛化版本中的某些template参数赋予明确的指定）。  
下面是一些对于Partial Specialization的意义的得体说法：  
**[Austem99]** - “所谓partial specialization的意思是提供另一份template定义式，而其本身仍为templatized”。  
**《泛型思维》**- “针对（任何）template参数更进一步的条件限制所设计出来的一个特化版本”。  
（并非“一定是对template参数指定某个参数值”）  
由此，面对以下这么一个class template：  
```
template<typename T>
class C {...};                              // 这个泛化版本允许（接受）T为任何型别
```
我们便很容易接受它有一个形式如下的partial specialization：  
```
template<typename T>
class C<T*> {...};                          // 这个特化版本仅适用于“T为原生指针的情况”
                                            // T为原生指针即为“T为任何型别”的一个进一步的限制
```
有了这项利器，我们便可以解决前述“内嵌型别”未能解决的问题。先前的问题是，原生指针并非class，因此无法为它们定义内嵌型别。现在，我们可以针对“迭代器之template参数为指针”者，设计特化版的迭代器。  
下面这个class template专门用来“萃取”迭代器的特性，而value type正是迭代器的特性之一：  
```
template<class I>
struct iterator_traits {
    typedef typename I::value_type value_type;
};
```
这个所谓的traits，其意义是，如果I定义有自己的value type，那么通过这个traits的作用，萃取出来的value_type就是I::value_type。换句话说，如果I定义有自己的value type，先前那个func()可以改写成这样：  
```
template<class I>
typename iterator_traits<I>::value_type            // 这一整行是函数回返型别
func(I ite)
{ return *ite; }
```
但这除了多一层间接性，又带来什么好处呢？好处是traits可以拥有特化版本。现在，我们令iterator_traits拥有一个partial specializations如下：  
```
template<class T>
struct iterator_traits<T*> {                       // 偏特化版本——迭代器是个原生指针
    typedef T value_type;
};
```
于是，原生指针int*虽然不是一种class type，亦可通过traits取其value type。这就解决了先前的问题。  
针对“指向常数对象的指针(pointer-to-const)”，下面这个式子得到什么结果：  
```
iterator_traits<const int*>::value_type
```
获得的是const int而非int。这是我们期望的吗？我们希望利用这种机制来声明一个暂时变量，使其型别与迭代器的value type相同，而现在，声明一个无法赋值(因const之故)的暂时变量没什么用！因此，如果迭代器是个pointer-to-const，我们应该设法令其value type为一个non-const型别。没问题, 只要另外设计一个特化版本，就能解决这个问题：  
```
template<class T>
struct iterator_traits<const T*> {                       // 偏特化版本——当迭代器是个pointer-to-const
    typedef T value_type;                                // 萃取出来的应该是个T而非const T
};
```
现在，我们都可以通过traits取出正确的(我们所期望的)value type了。  
下图说明了traits所扮演的“特性萃取机”角色，萃取各个迭代器的特性。这里所谓的迭代器特性，指的是迭代器的相应型别(associated types)。当然，若要这个“特性萃取机” traits能够有效运作，每一个迭代器必须遵循约定，自行以内嵌型别定义(nested typedef)的方式定义出相应型别(associated types) 这是一个约定，谁不遵守这个约定，谁就不能兼容于STL这个大家庭。  
![1661912016294(1)](https://user-images.githubusercontent.com/111267568/187577625-06551323-560c-438c-ba86-32d6c5e8ca51.png)  
根据经验，最常用到的迭代器相应型别有五种：value type、difference type、pointer、reference、iterator catagoly。如果你希望你所开发的容器能与STL水乳交融，一定要为你的容器的迭代器定义这五种相应型别。"特性萃取机”也会很忠实地将原汁原味榨取出来：
```
template <class I>
struct iterator_tralts {
    typedef typename I::iterator_category iterator_category; 
    typedef typename I::value_type value_type;
    typedef typename I::difference_type difference_type;
    typedef typename I::pointer pointer;
    typedef typename I::reference reference;
};
```
iterator_traits必须针对传入之型别为pointer及pointer-to-const者，设计特化版本。  
  
**3.2 迭代器相应型别**  
**3.2.1 value type**  
所谓value type，是指**迭代器所指对象的型别**。  
**3.2.2 difference type**  
difference type用来表示**两个迭代器之间的距离**，因此它也可以用来表示一个容器的最大容量，因为对于连续空间的容器而言，头尾之间的距离就是其最大容量。
例如STL的count()，其传回值就必须使用迭代器的difference type：  
```
template <class I, class T>
typename iterator_traits<I>::difference_type      // 这一整行是函数回返型别 
count(I first, I last, const T& value) {
    typenamie iterator_traits<I>::difference_type n = 0;
    for (; first != last; ++first) {
        if (*first == value)
            ++n;
    }
    return n;
}
```  
针对相应型别difference type，traits的如下两个(针对原生指针而写的)特化版本，以C++内建的ptrdiff_t(定义于`<cstddef>`头文件)作为原生指针的difference type：  
```
template <class I> 
struct iterator_traits {
    ...
    typedef typename I::difference_type difference_type;
};

// 针对原生指针而设计的“偏特化(partial specialization)”版
template <class T>
struct iterator_traits<T*> {
    ...
    typedef ptrdiff_t difference_type;
};

// 针对原生的pointer-to-const而设计的“偏特化(partial specialization)”版 
template <class T>
struct iterator_traits<const T*> {
    ...
    typedef ptrdiff_t difference_type;
};
```
现在，任何时候当我们需要任何迭代器I的difference type，可以这么写：  
```
typename iterator_traits<I>::difference_type
```  
**3.2.3 reference type**  
从“迭代器所指之物的内容是否允许改变”的角度观之，迭代器分为两种：不允许改变“所指对象之内容”者，称为constant iterators，例如`const int* pic;`；允许改变“所指对象之内容”者，称为mutable iterators，例如`int* pi;`；当我们对一个mutable iterators进行提领操作时，获得的不应该是一个右值(rvalue)，应该是一个左值(lvalue)，因为右值不允许赋值操作(assignment)，左值才允许。  
在C++中，函数如果要传回左值，都是以by reference的方式进行，所以当p是个mutable iterators时，如果其value type是T，那么*p的型别不应该是T，应该是T&。将此道理扩充，如果p是一个constant iterators，其value type是T，那么*P的型别不应该是const T，而应该是const T&。这里所讨论的*p的型别，即所谓的reference type。  
**3.2.4 pointer type**  
pointers和references在C++中有非常密切的关联。如果“传回一个左值，令它代表p所指之物”是可能的，那么“传回一个左值，令它代表p所指之物的地址”也一定可以。也就是说，我们能够传回一个pointer，指向迭代器所指之物。  
例如：  
```
Item& operator*() const { return *ptr; }
Item* operator->() const { return ptr; }
```
Item&便是reference type，而Item*便是其pointer type。  
现在我们把reference type和pointer type这两个相应型别加入traits内：  
```
template <class I>
struct iterator_traits { 
    typedef typename I::pointer	     pointer;
    typedef typename I::reference    reference；
);

//针对原生指针而设计的“偏特化版(partial specialization)”
template <class T>
struct iterator_traits<T*> {
    typedef T* pointer;
    typedef T& reference;
};

// 针对原生的pointer-to-const而设计的“偏特化版(partial specialization)”
template <class T>
struct iterator_traits<const T*> {
    typedef const T* pointer;
    typedef const T& reference;
};
```  
**3.2.5 iterator_category**  
首先，我们必须先讨论迭代器的分类。根据移动特性与施行操作，迭代器被分为五类：  
-> **Input Iterator**：这种迭代器所指的对象，不允许外界改变，只读（readonly）；  
-> **Output Iterator**：唯写（write only）；  
-> **Forward Iterator**：允许“写入型”算法（例如replace()）在此种迭代器所形成的区间上进行读写操作；  
-> **Bidirectional Iterator**：可双向移动。某些算法需要逆向走访某个迭代器区间（例如逆向拷贝某范围内的元素），可以使用Bidirectional Iterator；  
-> **Random Access Iterator**：前四种迭代器只供应一部分指针算术能力（前三种支持operator++，第四种再加上operator--），第五种则涵盖所有指针算术能力，包括p+n、p-n、 p[n]、p1-p2、p1<p2。  
下图可表示这些迭代器的分类与从属关系（直线与箭头代表的并非C++的继承关系，而是所谓concept（概念）与refinement（强化）的关系）：  

设计算法时，如果可能，我们尽量针对上图中的某种迭代器提供一个明确定义，并针对更强化的某种迭代器提供另一种定义，这样才能在不同情况下提供最大效率。**在研究STL的过程中**，**每一分每一秒我们都要谨记在心**，**效率是个重要课题**。假设有个算法可接受Forward Iterator，你以Random Access Iterator喂给它，它当然也会接受，因为一个Random Access Iterator必然是一个Forward Iterator，但是可用并不是最佳。  
**以advanced()为例**：  
该函数有两个参数，迭代器p和数值n；函数内部将p累进n次（前进n距离）。下面有三份定义，分别针对Input Iterator、Bidirectional Iterator、Random Access Iterator。  
```
template <class Inputiterator, class Distance> 
void advance_II(InputIterator& i, Distance n)
{
    //单向，逐一前进 
    while (n--) ++i;                 // 或写for (; n > 0; --n, ++i);
}

template <class BidirectionalIteratorr class Distance> 
void advance_BI(BidirectionalIterator& i, Distance n) {
    //双向，逐一前进
    if (n >= 0)
        while (n--) ++i;	    // 或写for (; n > 0; --n, ++i);
    else
        while (n++) --i;	    // 或写for (; n < 0; ++n, --i);
}  

template <class RandomAccessIteratorf class Distance> 
void advance_RAI(RandomAccessIterator& i, Distance n) {
    //双向，跳跃前进 
    i += n;
}
```  
当程序调用advance()时，应该选用(调用)哪一份函数定义呢？如果选择 advance_II()，对Random Access Iterator而言极度缺乏效率，原本O(1)的操作变成为O(N)；如果选择 advance_RAI()，则它无法接受Input Itercitor。我们需要将三者合一，下面是一种做法：
```
template <class InputIterator, class Distance> 
void advance(InputIterator& i, Distance n) {
    if (is_random_access_iterator(i))	           // 此函数有待设计
        advance_RAI(i, n);
    else if (is_bidirectional_iterator(i))         // 此函数有待设计
        advance_BI(i, n);
    else
        advance_II(i, n);
}
```
但是像这样在执行时期才决定使用哪一个版本，会影响程序效率，最好能够在编译期就选择正确的版本，重载函数机制可以达成这个目标。  
**设计考虑如下**：如果traits有能力萃取出迭代器的种类，我们便可利用这个“迭代器类型”相应型别作为advanced() 的第三参数。这个相应型别一定必须是一个class type，不能只是数值号码类的东西，因为编译器需仰赖它(一个型别)来进行重载决议(overloaded resolution)。下面定义五个classes，代表五种迭代器类型：  
```
//五个作为标记用的型别(tag types)
struct input„iterator_tag { };
struct output_iterator_tag { };
struct forward_iterator_tag : public input_iterator_tag { };
struct bidirectional_iterator_tag : public forward_iterator_tag { }; 
struct random_access_iterator_tag : public bidirectional_iterator_tag { };
```  
这些classes只作为标记用，所以不需要任何成员。至于为什么运用继承机制，稍后再解释。现在重新设计__advance()（由于只在内部使用，所以函数名称加上特定的前导符）,并加上第三参数，使它们形成重载：  
```
template <class InputIterator, class Distance>
inline void __advance(InputIterator& i, Distance n, input_iterator_tag)
{
    //单向，逐一前进
    while (n--) ++i;
}

//这是一个单纯的传递调用函数(trivial forwarding function)。稍后讨论如何免除之
template <class Forwarditerator, class Distance>
inline void __advance(Forwardlterator& i, Distance n, forward_iterator_tag)
{
    //单纯地进行传递调用(forwarding)
    advance(i, n, input_iterator_tag());
}

template <class Bidiectionallterator, class Distance>
inline void __advance(Bidiectionallterator& i, Distance n, bidirectional_iterator_tag)
{
    //双向，逐一前进
    if (n > 0)
        while (n--) ++i;
    else
        while (n++) --i;
}

template <class RandomAccessIterator, class Distance>
inline void __advance(RandomAccessIterator& i, Distance n, random_access_iterator_tag)
{
    //双向，跳跃前进
    i += n;
}
```  
注意上述语法，每个__advance()的最后一个参数都只声明型别，并未指定参数名称，因为它纯粹只是用来激活重载机制，函数之中根本不使用该参数。如果硬要加上参数名称也可以，画蛇添足罢了。  
行进至此，还需要一个对外开放的上层控制接口，调用上述各个重载的__advance()。这一上层接口只需两个参数？当它准备将工作转给上述的__advance()时，才自行加上第三参数：迭代器类型。因此，这个上层函数必须有能力从它所获得的迭代器中推导出其类型——这份工作自然是交给traits机制：  
```
template <class InputIterator, class Distance> 
inline void advance(Inputlterator& i, Distance n) {
    __advance(i, n, iterator_traits<InputIterator>::iterator_category()); 
}
```  
iterator_traits<Iterator>::iterator_category()将产生一个暂时对象，其型别应该隶属于前述五个迭代器类型之一。然后，根据这个型别，编译器才决定调用哪一个__advance()重载函数。  
因此，为了满足上述行为，traits必须再增加一个相应的型别：  
```
template <class I> 
struct iterator_traits {
    ...
    typedef typename I::iterator_category iterator_category; 
};

// 针对原生指针而设计的“偏特化版(partial specialization)”
template <class T>
struct iterator_traits<T*> { 
    ...
    // 注意，原生指针是一种Random Access Iterator 
    typedef random_access_iterator_tag iterator_category;
};

// 针对原生的pointer-to-const而设计的“偏特化版(partial specialization)”
template <class T> 
struct iterator_traits<const T*> {
    ...
    // 注意，原生的pointer-to-const是一种Random Access Iterator
    typedef random_access_iterator_tag iterator_category;
};
```  
任何一个迭代器，其类型永远应该落在“该迭代器所隶属之各种类型中，最强化的那个”。例如，int*既是Random Access Iterator，又是Bidirectional Iterator，同时也是Forward Iterator，而且也是Input Iterator，那么，其类型应该归属为random_access_iterator_tag。  
你是否注意到advance()的template参数名称取得好像不怎么理想：  
```
template <class InputIterator, class Distance> 
inline void advance (InputIterators& i, Distance n);
```  
按说advanced()既然可以接受各种类型的迭代器，就不应将其型别参数命名为InputIterator。这其实是**STL算法的一个命名规则**：**以算法所能接受之最低阶迭代器类型**，**来为其迭代器型别参数命名**。  
以class来定义迭代器的各种分类标签，不仅可以促成重载机制的成功运作（使编译器得以正确执行重载决议，overloaded resolution），另一个好处是，通过继承，我们可以不必再写“单纯只做传递调用”的函数（例如前述的advance()Forwardlterotor版）。如下例子可以说明：  
```
#include <iostream>

struct B {};                    // 比拟InputIterator
struct D1 : public B {};        // 比拟ForwardIterator
struct D2 : public D1 {};       // 比拟BidirectionalInterator

template <class I>
void function(I& i, B)
{
    std::cout<<"B version"<<std::endl;
}

template <class I>
void function(I& i, D2)
{
    std::cout<<"D2 version"<<std::endl;
}

int main(int argc, char **argv)
{
    int *p;
    function(p, B());         // 参数与参数完全符合，输出“B version”
    function(p, D1());        // 参数与参数不完全符合，但是D1继承了B，输出“B version”
    function(p, D2());        // 参数与参数完全符合，输出“D2 version”

    return 0;
}
```  
**3.3 std::iterator的保证**  
为了符合规范，任何迭代器都应该提供五个内嵌相应型别，以利于traits萃取，否则便是自别于整个STL架构，可能无法与其它STL组件顺利搭配。然而写代码难免遗漏，谁也不能保证不会有粗心大意的时候。如果能够将事情简化，就好多了。STL提供了一个iterator class如下，如果每个新设计的迭代器都继承自它，就可保证符合STL所需之规范：  
```
template <class Category,
          class T,
          class Distance = ptrdiff_t,
          class Pointer = T*,
          class Reference = T&>
struct iterator {
    typedef Category             iterator_category;
    typedef T                    value_type;
    typedef Distance             difference_type;
    typedef Pointer              pointer;
    typedef Reference            reference;
};
```  
iterator class不含任何成员，纯粹只是型别定义，所以继承它并不会有任何额外负担，由于后三个参数皆有默认值，故新的迭代器只需提供前两个参数即可。  
  
**总结**：**设计适当的相应型别(associated types)，是迭代器的责任。设计适当的迭代器，则是容器的责任。唯容器本身，才知道该设计出怎样的迭代器来遍历自己，并执行迭代器该有的各种行为（前进、后退、取值、取用成员…）。至于算法，完全可以独立于容器和迭代器之外自行发展，只要设计时以迭代器为对外接口就行**。  
详细源码剖析见：  













