_This page is maintained by [Alexandr Misevich](https://github.com/alex19999)_

---

### Motivation

A _cache_ is a hardware or software component that stores data so future requests for that data can be served faster. Data is transferred between memory and cache in blocks of fixed size, called cache lines or cache blocks. A _cache hit_ occurs when the requested line can be found in a cache, while a _cache miss_ occurs when it cannot. In the second case, it is needed to fetch necessary data from the main memory, which generates latency, and store it in the cache. In addition, it may be needed to evict another line from the cache to free space for the new one. 

Increase of _cache line size_ can have different effect on the performance. Firstly, larger cache line takes longer time to perform a cache line fill. Moreover, it takes longer time to evict lines from cache. **Thus, larger line size means larger miss penalty.** 

Secondly, if there are too big blocks, we may fetch unused data, while possibly evicting useful cache lines. As the result, miss rate goes up. However, the situation can be quite the opposite. If a program works with consecutive pieces of data, large cache blocks will decrease memory access latency. **In other words, larger line size takes advantage of spatial locality.**

### Methodology

This page is devoted to the study of the **L1 Instruction Cache**. Instruction cache is controlled by 3 values, which are configurable with Config objects: 
- cache size in bytes;
- cache associativity;
- size of cache line;


Class `CacheTagArray`(to get more information read [Cache-model ](https://github.com/MIPT-ILab/mipt-mips/wiki/Cache-model)) and subsidiary functions are used to reproduce the work of a real cache. On cache miss, _bubble_ occurs in pipeline and special long-latency loop port models memory access. Special thread `clock_instr_cache(Cycle cycle)` listens to that port and fill cache with actual data. 

The main target of the research is to determine the correlation between the **IPC**(instructions per cycle) and the cache parameters. Performance studies are made on instruction stress trace. Sensitivity to cache line size is demonstrated with dc_ic_stress.s. Since `dc_ic_stress.s` does not contain loops, there is not much sensitivity to cache size and/or number of ways. So, the only effective parameter is cache line size which corresponds to throughput of our fictitious memory->cache interface. Next table proves what was said before:

<table align="center">
    <tr>
        <td align="center"><img src="docs/img1.png?raw=true" alt="Cache size, bytes"></td>
        <td align="center">512</td>
        <td align="center">1024</td>
        <td align="center">2048</td>
        <td align="center">4096</td>
    </tr>
    <tr>
        <td align="center"><img src="docs/img2.png?raw=true" alt="IPC"></td>
        <td align="center">0.410101</td>
        <td align="center">0.410101</td>
        <td align="center">0.410101</td>
        <td align="center">0.410101</td>
    </tr>
</table>



### Results

Constant parameters of the simulation:
- instruction cache size in bytes = 2048;
- cache associativity = 4;
- number of instructions = 400.000.

The following results were obtained during the study:

<table align="center">
    <tr>
        <td align="center"><img src="docs/img1.png?raw=true" alt="Cache line size, bytes"></td>
        <td align="center">4</td>
        <td align="center">8</td>
        <td align="center">16</td>
        <td align="center">32</td>
        <td align="center">64</td>
        <td align="center">128</td>
        <td align="center">256</td>
        <td align="center">512</td>
    </tr>
    <tr>
        <td align="center"><img src="docs/img2.png?raw=true" alt="IPC"></td>
        <td align="center">0.041842</td>
        <td align="center">0.0803065</td>
        <td align="center">0.148593</td>
        <td align="center">0.25847</td>
        <td align="center">0.410101</td>
        <td align="center">0.580328</td>
        <td align="center">0.732299</td>
        <td align="center">0.842629</td>
    </tr>
</table>

Visually it looks like this:

![image](https://user-images.githubusercontent.com/11466405/37398016-2ea48238-278e-11e8-8715-de5fa0795032.png)
### Conclusion

The result obtained in the course of the study is quite expected. `dc_ic_stress.s` is just a simple stream of instructions without any loops, so all cache misses are 'cold' misses. In this case, larger cache line size causes more information in the cache that can be used in the future. As the result, IPC increases.