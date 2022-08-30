**1.迭代器初识**  
STL的中心思想在于：**将数据容器(containers)和算法(algorithms)分开**，**彼此独立设计**，**最后再以一帖胶着剂将它们撮合在一起**。容器和算法的泛型化，从技术角度来看并不困难，C++的class templates和function templates可分别达成目标，而迭代器则扮演着胶合剂的重要角色。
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

