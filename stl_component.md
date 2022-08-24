**STL六大组件 功能与使用**  
1.容器（containers）：各种数据结构，例如vector、list、deque、set、map等，用来存放数据（参见：）。从实现角度来看，其是一种class template。  
2.算法（algorithms）：各种常见算法，例如sort、search、copy、erase等（参见：）。从实现角度来看，其是一种function template。  
3.迭代器（iterators）：扮演容器和算法之间的粘合剂，所谓的“泛型编程”（参见：）。共5种类型，以及其他衍生变化。从实现角度来看，其是一种将operator*、operator->、operator++、operator--等指针相关操作予以重载的class template。所有容器都有自己专属的迭代器，故而，只有容器设计者自己才知道如何遍历自己的元素。原生指针也是一种迭代器。  
4.仿函数（functors）：行为类似函数，可作为算法的某种策略（参见）。从实现角度来看，其是一种重载了operator()的class或class template。一般函数指针可视为侠义的仿函数。  
5.配接器（adapters）：一种用来修饰容器或仿函数或迭代器的东西（参见：）。例如，STL提供的stack和queue看似是容器，其实只能算是一种配接器，因为其底层完全借助于deque。改变仿函数接口者，称之为仿函数配置器；改变容器接口者，称之为容器接口者；改变迭代器接口者，称之为迭代器接口者。  
6.配置器（allocators）：负责空间配置与管理（参见）：从实现角度来看，配置器是一个实现了动态空间配置、空间管理与释放的class template。  
