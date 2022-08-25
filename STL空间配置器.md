**1.SGI STL标准的空间配置器（std::allocator）**  
SGI标准的空间配置器，SGI从未使用过它，也不建议我们使用。其只是对C++ ::operator new和::operator delete做了一层薄薄的封装，提供它也只是为了回溯兼容。  
其代码可见stl_allocator.h  
**2.SGI STL特殊的空间配置器（std::alloc）**  

