**1.SGI标准的空间配置器（std::allocator）**  
::SGI标准的空间配置器，SGI从未使用过它，也不建议我们使用。其只是对C++ ::operator new和::operator delete做了一层薄薄的封装，提供它也只是为了回溯兼容。  
其代码可见stl_allocator.h  
**2.SGI特殊的空间配置器（std::alloc）**  
对于new算式而言，其内含两步操作：1）::operator new配置内存；2）调用构造初始化对象内容。对于delete算式也是一样：1）调用析构；2）调用::operator delete释放内存。  
STL allocator为了精密分工，决定将这两阶段区分开来，内存配置操作由std::allocate负责，内存释放由std::deallocate()负责，对象构造由::construct()负责，对象析构由::destroy()负责。  
配置器定义于`memory`头文件：  
```
#include <stl_alloc.h>  
#include <stl_construct.h>  
```
**2.1 先考虑构造与析构过程，其如下图所示：**  
![1661418029293(1)](https://user-images.githubusercontent.com/111267568/186622413-428f913f-cad6-414a-bd84-95c79b486984.png)  
详细源码剖析见：  
**2.2 再考虑空间配置与释放问题**  
对象构造后的空间配置和析构后的空间释放，由<stl_alloc.h>负责，其**设计理念**如下：  
a)向System Heap申请空间  
b)考虑多线程状态  
c)考虑内存不足的应变措施  
d)考虑“小型区块”过多可能造成的内存碎片问题  
**下面，我们暂不考虑多线程状态的情况：**  
首先，为了解决内存碎片问题，SGI设计了**双层级配置器**：  
**第一级配置器**：直接使用malloc和free；  
**第二级配置器**：视情况采用不同的策略，当配置区块超过128bytes时，视为“足够大”，便调用第一级配置器；当配置区块小于128bytes时，视之为“过小”，为了降低额外负担，便采用复杂的memory pool整理方式，而不再求助于第一级配置器。  
整个设计究竟只开放第一级配置器，还是开放第二级配置器，**取决于__USE_MALLOC宏是否被定义**。  
在源码中，**__malloc_alloc_template就是第一级配置器**，**__default_alloc_template就是第二级配置器**。然后根据__USE_MALLOC宏是否被定义，将配置器变量定义为alloc变量，需要提醒的是，alloc不接受任何template型别参数。  
```
#ifdef __USE_MALLOC
...   
typedef __malloc_alloc_template<0> malloc_alloc;  
...  
typedef malloc_alloc alloc; 
...    
#else  
...    
typedef __default_alloc_template<__NODE_ALLOCATOR_THREADS, 0> alloc;`  
...  
#endif
```  
无论alloc被定义为第一级配置器还是第二级配置器，SGI会为其再封装一个接口，使其符合STL规格：  
```
template<class _Tp, class _Alloc>  
class simple_alloc {  
public:  
    static _Tp* allocate(size_t __n) {...}  
    static _Tp* allocate(void) {...}  
    static void deallocate(_Tp* __p, size_t __n) {...}  
    static void deallocate(_Tp* __p) {...}  
}; 
``` 
**第一级配置器源码剖析**：  
SGI以malloc而非::operator new来配置内存（一个原因可能是历史因素，另一个原因可能是C++并未提供相应于realloc()的内存配置操作），因此，SGI必须仿真C++的set_new_handler()，而不能直接使用set_new_handler()。  
当第一级配置的allocate()和realloc()在调用malloc()和realloc()失败后，改调用_S_oom_malloc()和_S_oom_realloc()，后两者都有内循环，不断调用“内存不足处理例程”，期望在某次调用之后获得足够内存。当“内存不足处理例程”未被客端设定的时候，“内存不足处理例程”会调用__THROW_BAD_ALLOC__，丢出bad alloc异常信息，并调用exit(1)终止程序。  
**第二级配置器源码剖析**：  
如上所述，第二级配置器为了避免太多小额区快的内存碎片问题，多了一些机制。小额区块带来的不仅是内存碎片问题，配置时的额外负担（系统要多出空间来管理）也是一大问题。但是区块越小，额外负担就显得愈大，愈为浪费。  
二级配置器的做法是：当配置区块超过128bytes时，视为“足够大”，便调用第一级配置器；当配置区块小于128bytes时，视之为“过小”，则以内存池进行管理，此法又称为“次层级配置”：每次配置一大块内存，并维护与之对应的自由链表（free-list）。下次若有相同大小的内存需求，直接从free-lists拨出；如果客端释还小额区块，就将其回收到free-lists中。为了方便管理，二级配置器会主动将任何小额区块的内存需求量上调到8的倍数（例如30bytes->32bytes），并维护16个free-lists，各自管理8、16、24、32、40、48、56、64、72、80、88、96、104、112、120、128bytes的小额区块。  
**free-lists节点结构**如下：  
```
union _Obj {  
    union _Obj* _M_free_list_link;  
    char _M_client_data[1];    /* The client sees this.*/  
};
```  
**2.2.1 空间配置函数 allocate()**  
见如下流程图：  
![1661500337520](https://user-images.githubusercontent.com/111267568/186851692-817c8209-5430-47b4-b978-53aa9b6ba1ee.png)  
**2.2.2 空间释放函数 deallocate()**  
见如下流程图：  
![1661500908875](https://user-images.githubusercontent.com/111267568/186853400-dd001ed2-db2a-47b1-9dc6-9706d0f1d899.png)  
**2.2.3 重填函数 _S_refill()**  
见如下流程图：  
![1661502292650](https://user-images.githubusercontent.com/111267568/186857912-41b5cb38-164d-4dba-a773-e3c5bfacfb5b.png)  
主要注意的是，重填函数在新区块内建立free-list是从1开始的，因为0要分配给客端。  
**2.2.4 内存池 _S_chunk_alloc()**  
见如下流程图：  
![1661506211722](https://user-images.githubusercontent.com/111267568/186874093-cc2addef-9128-4983-af96-5f9198ee60f2.png)  
**详细源码剖析见**：  
**3.内存基本处理工具**  
STL定义有5个全局函数，作用于未初始化空间上，其对容器的实现很有帮助，前两个是我们前面提到的construct()和destroy()，另三个分别为uninitialized_copy()、uninitialized_fill()、uninitialized_fill_n()，其分别对应高层函数copy()、fill()、fill_n()，这些都是高层STL算法。如果要使用这三个函数，应该包含`<memory>`头文件，不过其实际定义在`<stl_uninitialized>`中。  
**3.1 uninitialized_copy**  
```
template <class _InputIter, class _ForwardIter>
inline _ForwardIter
uninitialized_copy(_InputIter __first, _InputIter __last,
                     _ForwardIter __result);
```
uninitialized_copy()使我们能够将内存的配置与对象的构造行为分离开来。如果作为输出目的地的［__result, __result + (__last - __first))范围内的每一个迭代器都指向未初始化区域，则uninitialized_copy()会使用拷贝构造函数, 给身为输入来源之［first, last)范围内的每一个对象产生一份复制品,放进输出范围中。  
C++标准规格书要求uninitialized_copy()具有“commit or rollback”语意，意思是要么“构造出所有必要元素"，要么(当有任何一个拷贝构造失败时)“不构造任何东西”。  
uninitialized_copy()特化了两个关于char*和wchar_t*的版本。  
函数实现流程图如下：  
![1661761669255](https://user-images.githubusercontent.com/111267568/187158337-782288a2-18e0-4030-a3f0-e81f47fadfba.png)  
**3.2 uninitialized_fill**  
```
template <class _ForwardIter, class _Tp>
inline void uninitialized_fill(_ForwardIter __first,
                               _ForwardIter __last, 
                               const _Tp& __x);
```
uninitialized_fill()也能够使我们将内存配置与对象的构造行为分离开来。如果[__first,__last)范围内的每个迭代器都指向未初始化的内存，那么uninitialized_fill()会在该范围内产生__x的复制品。  
C++标准规格书要求uninitialized_fill()具有“commit or rollback”语意，意思是要么“构造出所有必要元素"，要么(当有任何一个拷贝构造失败时)“不构造任何东西”。  
函数实现流程图如下：  
![1661760927371](https://user-images.githubusercontent.com/111267568/187155985-547c55dd-a965-4c52-8cb7-c4474e40a41f.png)  
**3.3 uninitialized_fill_n**  
```
template <class _ForwardIter, class _Size, class _Tp>
inline _ForwardIter 
uninitialized_fill_n(_ForwardIter __first, _Size __n, const _Tp& __x);
```
uninitialized_fill_n()也能够使我们将内存配置与对象构造行为分离开来。它会为指定范围内的所有元素设定相同的初值。如果[__first, __first + n)范围内的每一个迭代器都指向未初始化的内存，那么uninitialized_fill_n()会调用拷贝构造函数,在该范围内产生__x(上式第三参数)的复制品。  
C++标准规格书要求uninitialized_fill_n()具有“commit or rollback”语意，意思是要么“构造出所有必要元素"，要么(当有任何一个拷贝构造失败时)“不构造任何东西”。  
函数实现流程图如下：  
![1661761029160](https://user-images.githubusercontent.com/111267568/187156320-708ed886-e27a-4e28-a024-624159681598.png)  
详细源码剖析见：



 









