- [writing-a-memory-allocator@dmitrysoshnikov](http://dmitrysoshnikov.com/compilers/writing-a-memory-allocator/)
- [writing-a-pool-allocator(focused on different strategies of the Free-list allocation)@dmitrysoshnikov](http://dmitrysoshnikov.com/compilers/writing-a-pool-allocator)
- [Xmalloc@udemy](https://www.udemy.com/course/os-project-lmm)
- [malloc tutorial](https://danluu.com/malloc-tutorial/)

There are several memory allocators available on GitHub

1. **[jemalloc](https://github.com/jemalloc/jemalloc)**:
   - A general-purpose memory allocator with an emphasis on performance and scalability.
   - Known for its efficiency in multithreaded programs and fine-tuned for systems with high concurrency.

2. **[tcmalloc](https://github.com/google/tcmalloc)**:
   - Google's thread-caching malloc, designed for high-performance allocation and deallocation.
   - Frequently used in Google's infrastructure for its low latency and scalability.

3. **[rpmalloc](https://github.com/mjansson/rpmalloc)**:
   - A modern allocator designed for real-time and low-latency systems.
   - It provides a lock-free memory management approach.

4. **[mimalloc](https://github.com/microsoft/mimalloc)**:
   - A high-performance memory allocator developed by Microsoft.
   - Focuses on reducing fragmentation and improving the efficiency of memory usage.

5. **[slab allocator](https://en.wikipedia.org/wiki/Slab_allocation)**:
   - A slab allocator that works with fixed-size memory chunks.
   - Slab allocators are especially good for reducing fragmentation in specific use cases.

6. **[dlmalloc](https://github.com/ennorehling/dlmalloc)**:
   - Doug Lea's malloc (dlmalloc) is a well-known and widely used memory allocator.
   - It is designed to be efficient for both single-threaded and multithreaded programs.

7. **[buddy-system allocator](https://en.wikipedia.org/wiki/Buddy_memory_allocation)**:
   - An implementation of the buddy memory allocation system, a binary tree-based allocator often used in kernel memory management.

### mimalloc 
- [mimalloc 實作機制和改善](https://hackmd.io/@jserv/BynrpV0eB)
- [實作高效記憶體配置器](https://hackmd.io/@sysprog/HkNR4RVrn#Linux-%E6%A0%B8%E5%BF%83%E5%B0%88%E9%A1%8C-%E5%AF%A6%E4%BD%9C%E9%AB%98%E6%95%88%E8%A8%98%E6%86%B6%E9%AB%94%E9%85%8D%E7%BD%AE%E5%99%A8)
- [slab 記憶體配置器](https://hackmd.io/@sysprog/linux-slab)
