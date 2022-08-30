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



















