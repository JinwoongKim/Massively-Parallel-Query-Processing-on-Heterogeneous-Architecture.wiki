## Nvprof
Sometimes, you have no idea why the program shows better performance than others even though you wrote that program. Actually, it happens all the time for everyone, and that's why you need to know about [_**nvprof**_](http://docs.nvidia.com/cuda/profiler-users-guide/index.html#profiling-overview). Nvprof gives you more details about the performance in terms of global memory access patterns, throughput, cache hit/miss, etc.

Basically, Nvprof is the command-line profiling tool which is developed by [Nvidia](www.nvidia.com).

### Useful Options
`--profile-from-start off` option enables you to profile your program from `cudaProfilerStart();` to `cudaProfilerStop();`. That is, you can specify the scope to profile.

### Cautions!!
You don't need to put `-g` option into Makefile but you need to **REMOVE** `-default-stream per-thread` from Makefile to run metric/event collectors.

Also - for nvvp, please disabled `DumpToFile/DumpFromFile` functions.

### Example&log
